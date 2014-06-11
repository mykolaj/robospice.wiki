Browse [our gradle samples](https://github.com/octo-online/RoboSpice-samples/tree/gradle) to find out how to use RoboSpice and its extension modules.

Latest version of RoboSpice and extension modules can be found on [maven central](http://search.maven.org/#search%7Cga%7C1%7Crobospice).

You will find additional setup details below.

**Summary**
* [RoboSpice core](#robospice-core)
* [Spring Android module](#spring-android-module)
* [RoboSpice Google Http Java Client module](#ghttpclient)
* [ORMLite module](#ormlite)
* [Retrofit module](#retrofit)
* [UI SpiceList module](#ui-spicelist)

##<a id="robospice-core"></a>RoboSpice core

```groovy
compile 'com.octo.android.robospice:robospice:x.y.z'
```

##<a id="spring-android-module"></a>Spring Android module
 
 The [Spring Android module wiki page](https://github.com/octo-online/robospice/wiki/Spring-Android-module) details the goal of this module.

To use it under gradle add this dependency to your `build.gradle` file:

```groovy
compile 'com.octo.android.robospice:robospice-spring-android:x.y.z'
```

The RoboSpice Spring Android module uses [3 optional dependencies](https://github.com/octo-online/robospice/blob/master/extensions/robospice-spring-android-parent/pom.xml) for persistence : 

* using jackson
```groovy
compile 'org.codehaus.jackson:jackson-mapper-asl:x.y.z'
```

where x.y.z is the latest jackson 1 version.

* using gson 

```groovy
compile 'com.google.code.gson:gson:x.y.z'
```

where x.y.z is the latest gson version.

* using XML Serializer, you will need to add exclusions

```groovy
compile('org.simpleframework:simple-xml:x.y.z') {
  exclude module: 'xpp3'
  exclude group: 'stax'
}
```
where x.y.z is the latest simple XML Serializer version.


##<a id="ghttpclient"></a>RoboSpice Google Http Java Client module

 The [Google Http Java Client module wiki page](https://github.com/octo-online/robospice/wiki/Google-Http-Java-Client-module) details the goal of this module.

To use it under gradle add this dependency to your `build.gradle` file:

```groovy
compile 'com.octo.android.robospice:robospice-google-http-client:x.y.z'
```

The RoboSpice Google Http Java Client module uses [3 optional dependencies](https://github.com/octo-online/robospice/blob/master/extensions/robospice-google-http-client-parent/pom.xml) for persistence : 

* using jackson 1, you will need to add exclusions

```groovy
compile('com.google.http-client:google-http-client-jackson:x.y.z') {
  exclude module: 'xpp3'
  exclude group: 'stax'
}
```

* using jackson 2, you will need to add exclusions

```groovy
compile('com.google.http-client:google-http-client-jackson2:x.y.z') {
  exclude module: 'xpp3'
  exclude group: 'stax'
}
```

* using gson, you will need to add exclusions

```groovy
compile('com.google.http-client:google-http-client-gson:x.y.z') {
  exclude module: 'xpp3'
  exclude group: 'stax'
}
```

##<a id="ormlite"></a>ORMLite module

Check out the [ORMLite module wiki page](https://github.com/octo-online/robospice/wiki/ORMLite-module) for details about this module.

To use it under gradle add this dependency to your `build.gradle` file:

```groovy
compile 'com.octo.android.robospice:robospice-ormlite:x.y.z'
```

##<a id="retrofit"></a>Retrofit module

Check out the [Retrofit module wiki page](https://github.com/octo-online/robospice/wiki/Retrofit-module) for details about this module.

To use it under gradle add this dependency to your `build.gradle` file:

```groovy
compile 'com.octo.android.robospice:robospice-retrofit:x.y.z'
```

##<a id="ui-spicelist"></a>UI SpiceList module

Check out the [UI SpiceList module wiki page](https://github.com/octo-online/robospice/wiki/UI-SpiceList-module) for details about this module.

To use it under gradle add this dependency to your `build.gradle` file:

```groovy
compile 'com.octo.android.robospice:robospice-ui-spicelist:x.y.z'
```

##Special note on Jackson 2 

If you intend to use Jackson 2 and want to get an app that is compatible with Android SDK 8, you must not upgrade after version 2.2.3 of Jackson 2. After this, Jackson 2 is only compatible with Android SDK 9+.

##What's next ?


If you need any help setting up or using RoboSpice you can reach us on [Google Groups](https://groups.google.com/forum/#!forum/robospice)

