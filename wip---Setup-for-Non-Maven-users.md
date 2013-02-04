RoboSpice is a mavenized project. It means it uses maven and is easier to use with maven. We strongly encourage developers who don't use maven to move towards this technology as it leads to more industrial robustness than ant. If you are looking for Maven instruction take a look at [this page](https://github.com/octo-online/robospice/wiki/Setup-for-Maven-users).

However, we acknowledge that Maven's learning curve is stiff and Maven is not a standard on the Android platform. To make it easier for non-Maven developers to use RoboSpice, we provide its jars and all of its dependencies. You can find them in the _repository_ branch.

![Change branch](https://raw.github.com/octo-online/robospice/master/gfx/change-branch.png)

##<a id="robospice-core"></a>RoboSpice core

In order to use the core module download there jars:

* _robospice-cache-X.X.X.jar_
* _robospice-X.X.X.jar_
* _commons-io-X.X.X.jar_
* _commons-lang3-X.X.X.jar_

##<a id="spring-android-module"></a>Spring Android module

The [Spring Android module wiki page](https://github.com/octo-online/robospice/wiki/Spring-Android-module) details the goal of this module.
In order to use RoboSpice Spring Android module you need the jars of the core module and these jars:

* _spring-android-core-X.X.X.jar_
* _spring-android-rest-template-X.X.X.jar_
* _robospice-spring-android-X.X.X.jar_

The RoboSpice Spring Android module uses 3 optional dependencies for persistence :

* using Jackson _jackson-core-asl-X.X.X.jar_ and _jackson-mapper-asl-X.X.X.jar_

* using gson: _gson-X.X.X.jar_

* using XML Serializer: _simple-xml-X.X.X.jar_

##<a id="ghttpclient"></a>RoboSpice Google Http Java Client module

The [Google Http Java Client module wiki page](https://github.com/octo-online/robospice/wiki/Google-Http-Java-Client-module) details the goal of this module.

##<a id="ormlite"></a>ORMLite module

##<a id="ui-spicelist"></a>UI SpiceList module

##What's next ?


If you need any help setting up or using RoboSpice you can reach us on [Google Groups](https://groups.google.com/forum/#!forum/robospice)