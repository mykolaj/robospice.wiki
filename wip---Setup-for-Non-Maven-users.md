RoboSpice is a mavenized project. It means it uses maven and is easier to use with maven. We strongly encourage developers who don't use maven to move towards this technology as it leads to more industrial robustness than ant. If you are looking for Maven instruction take a look at [this page](https://github.com/octo-online/robospice/wiki/Setup-for-Maven-users).

However, we acknowledge that Maven's learning curve is stiff and Maven is not a standard on the Android platform. To make it easier for non-Maven developers to use RoboSpice, we provide its jars and all of its dependencies.

Please note that starting from ADT 17 you have to place all jars inside your project's _libs_ directory.

##<a id="robospice-core"></a>RoboSpice core

In order to use the core module download there jars:

* [robospice-cache-1.3.2-SNAPSHOT.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice/robospice-cache-1.3.2-SNAPSHOT.jar)
* [robospice-1.3.2-SNAPSHOT.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice/robospice-1.3.2-SNAPSHOT.jar?raw=true)
* [commons-io-1.3.2.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice/commons-io-1.3.2.jar?raw=true)
* [commons-lang3-3.1.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice/commons-lang3-3.1.jar?raw=true)

##<a id="spring-android-module"></a>Spring Android module

In order to use RoboSpice Spring Android module you need the jars of the core module and these jars:

* [spring-android-core-1.0.1.RELEASE.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice-spring-android/spring-android-core-1.0.1.RELEASE.jar?raw=true)
* [spring-android-rest-template-1.0.1.RELEASE.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice-spring-android/spring-android-rest-template-1.0.1.RELEASE.jar?raw=true)
* [robospice-spring-android-1.3.2-SNAPSHOT.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice-spring-android/robospice-spring-android-1.3.2-SNAPSHOT.jar?raw=true)

The RoboSpice Spring Android module uses 3 optional dependencies for persistence :

* using Jackson [jackson-core-asl-1.9.11.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice-spring-android/jackson-core-asl-1.9.11.jar?raw=true) and [jackson-mapper-asl-1.9.11.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice-spring-android/jackson-mapper-asl-1.9.11.jar?raw=true)

* using gson: [gson-2.2.2.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice-spring-android/gson-2.2.2.jar?raw=true)

* using XML Serializer:  [simple-xml-2.6.9.jar](https://github.com/octo-online/robospice/blob/repository/dependencies/1.3.2-SNAPSHOT/robospice-spring-android/simple-xml-2.6.9.jar?raw=true)

##<a id="ghttpclient"></a>RoboSpice Google Http Java Client module

##<a id="ormlite"></a>ORMLite module

##<a id="ui-spicelist"></a>UI SpiceList module

##What's next ?


If you need any help setting up or using RoboSpice you can reach us on [Google Groups](https://groups.google.com/forum/#!forum/robospice)