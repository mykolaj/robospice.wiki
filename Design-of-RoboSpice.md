# Overview 


RoboSpice consists of different modules that are organized in layers, like an onion :

<img src="https://raw.github.com/octo-online/robospice/master/gfx/robospice-1.3.0-design.png" alt="Overview of RoboSpice'sdesign" width="350px"/>


# Module RoboSpice Cache

The very inner core of RoboSpice is made up of RoboSpice Cache. This module offers persistency to POJOs. It can simply save them in any format and load them from any format. Of course, this behavior is defined in the abstract class _ObjectPersister_, but it is possible to extend it to support any kind of persistency. 

## _ObjectPersister_

We will see that extensions of RoboSpice offer various implementation of the class _ObjectPersister_. The RoboSpice Cache also provides a few of them, for saving and loading data as :
* simple strings in text files
* binary data using _java.io.Inputstream_
* big binaries using _java.io.Inputstream_ is alternative when you deal with larger data (e.g. bigger images), it will reduce memory consumption.

## _CacheManager_

From a software design point of view, the RoboSpice Cache module implements the [Chain Of Responsibility design pattern](http://en.wikipedia.org/wiki/Chain-of-responsibility_pattern): 
* The _CacheManager_ holds an ordered list of _ObjectPersister_ instances.
* Every _ObjectPersister_ instance knows the POJO class it can save and it will be responsible for saving and loading it.
* When the CacheManager is asked to load or save some POJO, it will be passed 2 parameters: 
    * a CacheKey
    * a POJO Class
* With that information, the CacheManager will ask all ObjectPersisters whether they can handle the required class.
    * If so, the ObjectPersister will load or save it as appropriate.
    * If no ObjectPersister inside the CacheManager can persist that Class, it will be logged.

## _ObjectPersisterFactory_

Suppose you use REST requests: you request POJOs of different classes, and the results of the requests are all formatted using JSON. You want the _CacheManager_ to save those data. But it would be suboptimal to add an ObjectPersister for each class of POJO you are interested in. Moreover those persisters are going to load and save the data exactly in the same way for each class.

The _ObjectPersisterFactory_ class comes to the rescue. Objects of this class can create _ObjectPersister_ instances on demand for a specific class. You can add _ObjectPersisterFactory_ instances to the _CacheManager_ Chain Of Responsability in the same way as as you can add _ObjectPersister_ instances because both classes implement the _Persister_ interface.

You can control the set of classes an  _ObjectPersisterFactory_ can handle via its constructor. By default, every _ObjectPersisterFactory_ instance will try to handle all classes and create an  _ObjectPersister_ for them.

# Module RoboSpice Core

This module is the conceptual core of RoboSpice. This is the module that contains everything related to 
* executing requests
* using an Android Service to process requests 
* getting request results or errors back to the main thread.

## Long running background tasks, not only networking

Historically, RoboSpice was designed to handle network requests. Nevertheless, we quickly realized that it was indeed a good idea to execute every long running background task inside an Android Service. Networking is one long (or potentially long) process, but RoboSpice offers a solution for other long-running processess, such as data access or time-consuming computations. The advantages of using a Service remain exactly the same.

RoboSpice can be used in a totally network-unaware mode. We provide a clear sample for this case in samples Section.

## Networking by default, with permissions

By default, as explained, Robospice has been designed to ease network processing. Thus, every application using RoboSpice, unless it explicitly uses non-default _NetworkStateChecker_ (see above), will have to declare certain permissions in its AndroidManifest.xml file: 
* permission to use internet: **android.permission.INTERNET**
* permission to query the state of the network: **android.permission.ACCESS_NETWORK_STATE**

## Protocol agnosticism

_RoboSpice Core Module doesn't rely on any particular network protocol._  Rather, it has been designed to support all of them and is not tied to a single one. This is true for all TCP/IP layer. Its versatility depends on this feature. That's the reason why RoboSpice will never deal with HTTP error codes.

Nevertheless, the extensions provide various mechanisms to deal with specific network protocols. They provide out-of-the-box support for advanced object serialization and deserialization from and to the network in formats such as JSON, XML and others.

## _SpiceRequest_

A _SpiceRequest_ is a basic RoboSpice object that performs the actual background task. Developers will subclass this class and override the _loadDataFromNetwork()_ method and "do their stuff" there.

_SpiceRequest_ instances will be processed inside an Android Service. In other words, the _loadDataFromNetwork()_ method will be called inside by Android Service. Request processing is multi-threaded on RoboSpice.

_SpiceRequest_ is a generic class. You will have to parameterize it with the type of the class that you want _loadDataFromNetwork()_ to return. For instance, a _SpiceRequest_ subclass that fetches tweets from Twitter will be declared as extending _SpiceRequest&lt;Tweet>_.

The result returned by _loadDataFromNetwork()_ is cached using the RoboSpice Cache module (see above). When an application executes a _SpiceRequest_, it can determine whether or not cached will be used, by passing a "maximum expiry date." If the cache contains no sufficiently recent data, then _loadDataFromNetwork()_ will be called again (and the result stored in cache).

A _SpiceRequest_ is identified inside RoboSpice by a "compound" key made of: 
* a cacheKey given at execution
* the class of its result
 
A _SpiceRequest_ can be cancelled at any time. RoboSpice will drop them off as soon as possible (and notify their listeners of their cancellation, see below).

While RoboSpice processes _SpiceRequest_ instances inside a Service, applications will receive the result of the _loadDataFromNetwork()_ method on the UI Thread. 

## _RequestListener_

_RequestListener_ instances are basic RoboSpice objects that will get notified of the processing of a _SpiceRequest_. All notifications will occur on the UI Thread. 

Typically, _RequestListener_ are inner classes of the "launching context," that is, the Activity, Fragment (or Application or Service, etc.) that executes the _SpiceRequest_.

To create a _RequestListener_, create a new class that implements _RequestListener_ parameterized with the type of object returned by a successful request, and that define two methods: 
* one that will be called in case of success: _onRequestSuccess()_
* another that will be called in case of failure: _onRequestFailure()_

Eath methods will be passed an argument.  In case of success, the argument will be the result of the _SpiceRequest_; on failure the argument will be an instance of _SpiceException_.

### _RequestProgressListener_

_RequestProgressListener_ is a second interface that allows a _RequestListener_ to be aware of the progress of the processing of a _SpiceRequest_.

## _SpiceService_

Every application using Robospice has to declare (at least) a _SpiceService_ in its AndroidManifest.xml file. 

A _SpiceService_ is an Android Service that can process any _SpiceRequest_ instance. It owns a  _CacheManager_, a  _NetworkStateChecker_ and a set of _SpiceRequest_ instances to execute and their associated _RequestListener_ instances.

It is responsible for :
* queueing requests 
* processing them (using multi-threading). This involves
     * checking if the result of _SpiceRequest_ is stored by its _CacheManager_  
     * calling the _loadFromNetwork_ of the _SpiceRequest_
     * saving the result of _SpiceRequest_ via its _CacheManager_
* notifying every _RequestListener_ associated with the _SpiceRequest_

Extensions provide all setup _SpiceService_ subclass that can be used out of-the-box to ease specific network data formats and cache them using these formats. 

## _SpiceManager_

_SpiceManager_ is a basic RoboSpice object that executes requests. _SpiceManager_ instances are bound to "launching contexts:" every context (Activity, Fragment, etc.) that wants to execute _SpiceRequests_ has to create its own _SpiceManager_ and bind it to its life cycle. 

The _SpiceManager_ is aware of life cycle changes and, when the "launching context" gets destroyed, it will remove all _RequestListener_ instances that would have notified the dying context. Thus _SpiceManager_ instances have life cycles too.

From a software design point of view, _SpiceManager_ instances are an asynchronous façade for using a _SpiceService_ : they will bind to a _SpiceService_ and ask it to effectively process every _SpiceRequest_ and notify their _RequestListeners_. As binding to a service is asynchronous on Android, a _SpiceManager_ will wait to be bound, queuing requests in the meantime, and pass them to the _SpiceService_ when bound to it.

Due to the Architecture of Android, multiple _SpiceManager_ instances can bind to a single shared _SpiceService_. If there is no _SpiceService_, a _SpiceManager_ will start one when executing a first request.

# Extensions

Most extensions provide both additional persistence capacities to RoboSpice Cache Module and helpers to handle a specific network exchange formats like JSON (or XML or protobuf etc.).

The goal of extensions is to enhance existing adopted technologies and provide them with both caching and the ideal context of execution : an Android Service.

We consider extensions as extensions, and they are not the core of RoboSpice. The RoboSpice team is open to add new extensions if you want to contribute some.

## Spring Android module

This extension has [it own wiki page](https://github.com/octo-online/robospice/wiki/Spring-Android-module).

This module is composed of :
* classes that extend _SpiceRequest_ and _SpiceService_, helpers to create Spring Android queries.
* classes dedicated to persistence of Spring Android data formats.

## Google Http Java Client module

This extension has [it own wiki page](https://github.com/octo-online/robospice/wiki/Google-Http-Java-Client-module).

This module is composed of :
* classes that extend _SpiceRequest_ and _SpiceService_, helpers to create Google Http Java Client queries.
* classes dedicated to persistence of Google Http Java Client data formats.


## Retrofit module

This extension has [it own wiki page](https://github.com/octo-online/robospice/wiki/Retrofit-module).

This module is composed of :
* classes that extend _SpiceRequest_ and _SpiceService_, helpers to create Retrofit queries.
* classes dedicated to persistence of Retrofit data formats.

## ORMLite module
This extension has [it own wiki page](https://github.com/octo-online/robospice/wiki/ORMLite-module).

This module is composed of :
* classes dedicated to persistence of POJOs inside a database using ORMLite.

## UI Spice List module
This extension has [it own wiki page](https://github.com/octo-online/robospice/wiki/UI-SpiceList-module).

This module is composed of :
* classes dedicated to display Android ListViews containing images loaded from the network.

# Samples

Since release 1.4.0 of RoboSpice, we provide samples for all the core modules and extensions. 
Samples are located in the RoboSpice Samples repo on GitHub. They are standalone projects, as simple as possible to give examples of RoboSpice's modules usages.

We are open to adding new samples if you want to contribute one.

Samples work both with a maven/ADT configuration and an ant/ADT configuration.

# Git architecture

RoboSpice uses 2 GitHub repositories :
* one for core and extensions modules
* the second one for the samples

This allows us to have a more modular permission approach for contributors and follows elegantly our maven architecture.

# Maven architecture

All modules are composed of :
* a parent artefact that manages dependencies and plugins specific to a module
* a child artefact for the module himself (a jar)
* a child artefact for testing the module

All parent artefacts have a common parent artefact that manages dependencies and plugins commons to modules.

Naming convention of the modules and artefact is strict since 1.4.0 and will not evolve for 1.X further releases. For historic reasons, the RoboSpice Core maven artefact is not called robospice-core but robospice.

Core and extensions modules can be built separately, with or without tests, and altogether.

Samples, on the other hands, don't constitute a whole but are strictly autonomous projects and maven artefacts (that should never get deployed to global maven repositories). Samples have been designed to demonstrate both RoboSpice programmatic usage and dependency management using both maven and ant.

# Testing & Continuous Integration & Quality

RoboSpice has over 200 tests. The RoboSpice team is focused on testing and testability. Robustness is our main goal. 

RoboSpice is under Continuous Integration at CloudBees. 
All builds are monitored under PMD + Findbugs + Checkstyle to ensure maximum quality.

We are open to new testing techniques, new tests and new quality analysis tools or peer reviews.