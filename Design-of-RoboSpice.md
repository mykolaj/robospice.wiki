# Overview 


RoboSpice consists of different modules that are organized in layers, like an onion :

<img src="https://raw.github.com/octo-online/robospice/master/gfx/robospice-1.3.0-design.png" alt="Overview of RoboSpice'sdesign" width="350px"/>


# Module RoboSpice Cache

The very inner core of RoboSpice is made up of RoboSpice Cache. this module offers persistency to POJOs. It can simply save them in any format and load them from any format. Of course, this behavior is defined in the abstract class _ObjectPersister_ but it is possible to extend it to support any kind of persistency. 

## _ObjectPersister_

We will see that extensions of RoboSpice offer various implementation of the class _ObjectPersister_. The RoboSpice Cache also provides a few of them, for saving & loading data as :
* simple strings in text files
* binary data using _java.io.Inputstream_
* big binaries using _java.io.Inputstream_ is alternative when you deal with larger data (e.g. bigger images), it will reduce memory consumption.

## _CacheManager_

From a software design point of view, the RoboSpice Cache module implements the Chain Of Responsability design pattern : 
* The _CacheManager_ holds an ordered list of _ObjectPersister_ instances.
* Every _ObjectPersister_ instance knows the POJO class it can save and it will be responsible for saving / loading it.
* When the CacheManager is asked to load/save some POJO, it will be passed 2 parameters : 
    * a CacheKey
    * a POJO Class
* With that information, the CacheManager will ask all ObjectPersisters whether they can handle the required class.
    * If so, the ObjectPersister will load/save it.
    * If no ObjectPersister inside the CacheManager can persist that Class, it will be logged.

## _ObjectPersisterFactory_

Suppose you use REST requests : you are used to request different POJO classes. The results of the requests are all formatted using JSON. You want the _CacheManager_ to save those data. But it would be quite painfull to add an ObjectPersister for each class of POJO you are interested in. MoreOver those persisters are gonna load & save the data exactly in the same way for each class...

 _ObjectPersisterFactory_ come to the rescue. They can create _ObjectPersister_ instances on demand for a specific class. You can add _ObjectPersisterFactory_ instances to the _CacheManager_ Chain Of Responsability in the same way as an _ObjectPersister_ as both classes implement a common interface.

You can control the set of classes an  _ObjectPersisterFactory_ can handle via its constructor. By default, every _ObjectPersisterFactory_ instance will try to handle all classes and create an  _ObjectPersister_ for them.

# Module RoboSpice Core

This module is the conceptual core of RoboSpice. This is the module that contains everything related to 
* executing requests
* using an Android Service to process them 
* get the result or errors back in the main thread.

## Long running background tasks, not only networking

Historically, RoboSpice was designed to handle network requests. Nevertheless, we quickly realized that it was indeed a good idea to execute every long running background task inside an Android Service. Networking is long (or potentially long) but RoboSpice offers a solution for long processing, long data access, etc. The advantages of using a Service remain exactly the same.

RoboSpice can be used in a totally network unaware mode. We provide a clear sample for this case in samples Section.

## Networking by default, with permissions

By default, as we told, Robospice has been designed to ease network processing. Thus, every app using RoboSpice, except if it explicitly uses non default _NetworkStateChecker_ (see above) will have to declare a few permissions in its AndroidManifest.xml file : 
* permission to use internet
* permission to query the state of the network

## Protocole agnosticism

_RoboSpice Core Module doesn't rely on any network protocole._ It has been designed to support all of them and is not tied to a single one. This is true for all TCP/IP layer. It's versatility depends on this feature. That's the reason why RoboSpice will never deal with HTTP error codes for instance.

Nevertheless, the extensions provide various mechanisms to deal with specific network protocols. They, indeed provide out-of-the-box support for advanced Object serialization/deserialization from/to the network like JSON, XML, etc.

## _SpiceRequest_

A _SpiceRequest_ is a basic RoboSpice object that performs the actual background task. Developers will subclass this class and override the _loadDataFromNetwork_ method and "do their stuff" here.

_SpiceRequest_ instances will be processed inside an Android Service. In other words, the _loadDataFromNetwork_ will be called inside by Android Service. Request processing is multi-threaded on RoboSpice.

_SpiceRequest_ is a generic class. You will have to parametrize it with the class of the result you want from _loadDataFromNetwork_. For instance a _SpiceRequest_ that fetches tweets from Tweeter will be declared as a _SpiceRequest<Tweet>_.

The result returned by _loadDataFromNetwork_ is stored in cache using the RoboSpice Cache module (see above). When an app executes a _SpiceRequest_, it can decide if hits from the cache are accepted or not, by passing a "maximum expiry date". If no hits is found in the cache, and is recent enough, then _loadDataFromNetwork_ will be called again (and the result stored in cache).

_SpiceRequest_ are identified inside RoboSpice by a "compound" key made of : 
* a cacheKey given at execution
* the class of their result
 
_SpiceRequest_ can be cancelled at any time. RoboSpice will drop them off as soon as possible (and notify their listeners of their cancellation, see below).

While RoboSpice processes _SpiceRequest_ instances inside a Service, applications will receive the result of the _loadDataFromNetwork_ method on the UI Thread. 

## _RequestListener_

_RequestListener_ are basic RoboSpice objects that will get notified of the processing of a _SpiceRequest_. All notifications will occur on the UI Thread. 

Typically, _RequestListener_ are inner classes of the "launching context" : the Activity, Fragment (or Application or Service, etc.) that executes the _SpiceRequest_.

To create a _RequestListener_, create a new class that implements _RequestListener_ and add it 2 methods : 
* one that will be called in case of success
* the second in case of failure

Both methods, have arguments that will carry either the result of the _SpiceRequest_ or an exception if a problem occurred.

### _RequestProgressListener_

_RequestProgressListener_ is a second interface that allows a _RequestListener_ to get aware of the progress of the processing of a _SpiceRequest_.

## _SpiceService_

Every application using Robospice has to declare (at least) a _SpiceService_ in its AndroidManifest.xml file. 

A _SpiceService_ is an Android Service that can process any _SpiceRequest_ instance. It owns a  _CacheManager_, a  _NetworkStateChecker_ and a set of _SpiceRequest_ instances to execute and their associated _RequestListener_ instances.

It is responsible for :
* queueing requests 
* processing them (using multi-threading). This involves
     * checking if the result of _SpiceRequest_ is stored by its _CacheManager_  
     * calling the _loadFromNetwork_ of the _SpiceRequest_
     * saving the result of _SpiceRequest_ via its _CacheManager_
* notifying every _RequestListener_ associated to the _SpiceRequest_

Extensions provide all setup _SpiceService_ subclass that can be used out of-the-box to ease specific network data formats and cache them using these formats. 

## _SpiceManager_

_SpiceManager_ is a basic RoboSpice Object that executes requests. _SpiceManager_ instances are bound to "launching contexts" : every context (Activity or Fragment or etc.) that wants to execute _SpiceRequests_ has to create its own _SpiceManager_ and bind it to its life cycle. 

The _SpiceManager_ is aware of life cycle changes and, when the "launching context" gets destroyed, it will remove all _RequestListener_ instances that would have notified the dying context. Thus _SpiceManager_ instances have life cycles too.

From a software design point of view, _SpiceManager_ instances are an asynchronous façade for using a _SpiceService_ : they will bind to a _SpiceService_ and ask it to effectively process every _SpiceRequest_ and notify their _RequestListeners_. As binding to a service is asynchronous on Android, a _SpiceManager_ will wait to be bound, queuing requests in the meantime, and pass them to the _SpiceService_ when bound to it.

Due to the Architecture of Android, multiple _SpiceManager_ instances can bind to a single shared _SpiceService_. If there is no _SpiceService_, a _SpiceManager_ will start one when executing a first request.

# Extensions

Most extensions provide both additional persistence capacities to RoboSpice Cache Module and helpers to handle a specific network exchange formats like JSON (or XML or protobuf etc.).

The goal of extensions is to enhance existing adopted technologies and provide them with both caching and the ideal context of execution : an Android Service.

We consider extensions as extensions, and they are not the core of RoboSpice. The RoboSpice team is open to add new extensions if you want to contribute some.

## Spring Android module

Spring Android is a library that makes it easy to perform REST requests and get communicate with web services using POJOs. 

This module provides support for : 
* all supported network data format of Spring Android : JSON (via Gson/Jackson) and XML
* caching the results of _SpiceRequest_ in this formats
* pre-setup _SpiceService_ subclasses

Basically, a _SpringAndroidSpiceService_ will have the ability to provide every _SpringAndroidSpiceRequest_ with a Spring Android Rest Template to ease creating REST requests and transforming them into POJOs.

## Google Http Java Client module

Same as the Spring Android module but using Google Http Java Client for Android. We believe this module to be faster and more light-weight than Spring Android.

It supports : 
* data formats : JSON/XML/Protobuf via Gson/Jackson 1 & 2
* caching the results of _SpiceRequest_ in this formats
* pre-setup _SpiceService_ subclasses

Basically, a _GoogleHttpClientSpiceService_ will have the ability to provide every _GoogleHttpClientSpiceRequest_ with a Spring Android HttpRequestFactory to ease creating REST requests and transforming them into POJOs.

## Retrofit module

Same as the Spring Android module but using Retrofit. We believe this module to be easier to use than SpringAndroid and, anyhow interesting from a design point of view.

It supports : 
* data formats : JSON via Gson
* caching the results of _SpiceRequest_ in this formats
* pre-setup _SpiceService_ subclasses

Basically, a _RetrofitSpiceService_ will have the ability to provide every _RetrofitSpiceRequest_ with a Retrofit RESTAdapter to ease creating REST requests and transforming them into POJOs.

## ORMLite module

This module provides caching of POJOs inside a database using ORMLite.
It only supports caching, no networking.

## UI Spice List module

This module allows to create Android ListViews that contain images loaded from the network. It may seem easy but actually providing a good, robust, smooth and memory efficient solution to this problem is far from trivial. 

This module hides much of that complexity and let you focus on UI and defining domain POJOs.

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

All parent artefact have a common parent artefact that manages dependencies and plugins commons to modules.

Naming convention of the modules and artefact is strict since 1.4.0 and will not evolve for 1.X further releases. For historic reasons, the RoboSpice Core maven artefact is not called robospice-core but robospice.

Core and extensions modules can be built separately, with or without tests and altogether.

Samples, on the other hands, don't constitute a whole but are strictly autonomous projects and maven artefacts (that should never get deployed to global maven repositories). Samples have been designed to demonstrate both RoboSpice programmatic usage and dependency management using both maven and ant.

# Testing & Continuous Integration & Quality

RoboSpice has over 140 tests. The RoboSpice team is focused on testing and testability. Robustness is our main goal. 

RoboSpice is under Continuous Integration at CloudBees. 
All builds are monitored under PMD + Findbugs + Checkstyle to ensure maximum quality.

We are open to new testing techniques, new tests and new quality analysis tools or peer reviews.