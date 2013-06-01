RoboSpice is a mavenized project. It means it uses maven and is easier to use with maven. We strongly encourage developers who don't use maven to move towards this technology as it leads to more industrial robustness than ant. If you are looking for Maven instruction take a look at [this page](https://github.com/octo-online/robospice/wiki/Setup-for-Maven-users).

*However, we acknowledge that Maven's learning curve is stiff and Maven is not a standard on the Android platform. To make it easier for non-Maven developers to use RoboSpice, we provide RoboSpice jars and all their dependencies.*


**You can find all RoboSpice jars in our [repository branch](https://github.com/octo-online/robospice/tree/repository).**

<img alt="Switch to the repo branch on github" src="https://raw.github.com/octo-online/robospice/master/gfx/arrow-screenshot.png" width="280px"/>

**Replace the x.y.z with the latest version available on our repository**

##<a id="robospice-core"></a>RoboSpice core

In order to use the core module download there jars:

* _robospice-cache-x.y.z.jar_
* _robospice-x.y.z.jar_
* _commons-io-x.y.z.jar_
* _commons-lang3-x.y.z.jar_

##<a id="spring-android-module"></a>Spring Android module

The [Spring Android module wiki page](https://github.com/octo-online/robospice/wiki/Spring-Android-module) details the goal of this module.
In order to use RoboSpice Spring Android module you need the jars of the core module and these jars:

* _spring-android-core-x.y.z.jar_
* _spring-android-rest-template-x.y.z.jar_
* _robospice-spring-android-x.y.z.jar_

The RoboSpice Spring Android module uses 4 optional dependencies for persistence :

* using Jackson : add _jackson-core-asl-x.y.z.jar_ and _jackson-mapper-asl-x.y.z.jar_ (mind to remove jackson2 jars)

* using Jackson2 : add  _jackson-databind-x.y.z.jar_, _jackson-annotations_ and _jackson-core_ (mind to remove jackson1 jars)

* using gson : add _gson-x.y.z.jar_

* using XML Serializer : add _simple-xml-x.y.z.jar_

##<a id="ghttpclient"></a>RoboSpice Google Http Java Client module

The [Google Http Java Client module wiki page](https://github.com/octo-online/robospice/wiki/Google-Http-Java-Client-module) details the goal of this module.

In order to use RoboSpice Google Http Java Client module you need the jars of the core module and these jars:

* _robospice-google-http-client-x.y.z.jar_
* _google-http-client-android-x.y.z.jar_
* _google-http-client-x.y.z.jar_
* _jsr305-x.y.z.jar_
* _guava-jdk5-x.y.z.jar_

The RoboSpice Google Http Java Client module uses 3 optional dependencies for persistence :

* using jackson 1 : add _google-http-client-jackson-1.x.y.z-beta.jar_ and _jackson-core-asl-x.y.z.jar_
* using jackson 2 : add _google-http-client-jackson2-x.y.z-beta.jar_ and _jackson-core-x.y.z.jar_
* using using gson: : add _google-http-client-gson-x.y.z.jar_ and _gson-x.y.z.jar_

##<a id="ormlite"></a>ORMLite module

The [ORMLite module wiki page](https://github.com/octo-online/robospice/wiki/ORMLite-module) details the goal of this module.

To use this module you will need the following jars:

* _robospice-ormlite-x.y.z.jar_
* _ormlite-core-x.y.z.jar_
* _ormlite-android-x.y.z.jar_

And if you haven't added already:

* _robospice-cache-x.y.z.jar_
* _commons-io-x.y.z.jar_
* _commons-lang3-x.y.z.jar_

##<a id="ui-spicelist"></a>UI SpiceList module

Check out the [UI SpiceList module wiki page](https://github.com/octo-online/robospice/wiki/UI-SpiceList-module) for details about this module.

In order to use this module you need the jars of the core module and this jar:

* _robospice-ui-spicelist-x.y.z.jar_

##What's next ?

Take a look at ["Proguard configuration for RoboSpice projects" wiki page](https://github.com/octo-online/robospice/wiki/Proguard-configuration-for-RoboSpice-projects) to learn how to shrink your application file size.

If you need any help setting up or using RoboSpice you can reach us on [Google Groups](https://groups.google.com/forum/#!forum/robospice)