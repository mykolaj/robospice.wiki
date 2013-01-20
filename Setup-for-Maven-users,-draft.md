#Setup for Maven users

##RoboSpice version declaration

First of all, in order to simplify libraty evolution we advice you to declare the `robospice.version` as a property in your `pom.xml`:

```xml
<properties>
    <robospice.version>1.4.0</robospice.version>
</properties>
```


##RoboSpice core
As the name suggest this is the core of RoboSpice. It is the only mandatory dependency you have to use. 

```xml
<dependency>
	<groupId>com.octo.android.robospice</groupId>
	<artifactId>robospice</artifactId>
	<version>${robospice.version}</version>
</dependency>
```

Current RoboSpice version is 1.4.0

##RoboSpice Android Spring module
If you are going to use RoboSpice for performing REST requests you would probably want to use this module. It provides integration with [Spring for Android](http://www.springsource.org/spring-android) which provide a great [REST client](http://static.springsource.org/spring-android/docs/1.0.x/reference/html/rest-template.html) making the effort of performing REST requests a breeze.
Further informations can be found on [Spring Android module wiki page](https://github.com/octo-online/robospice/wiki/Spring-Android-module).

To use _RoboSpice Android Spring module_ module just add this dependency to your `pom.xml`file:

```xml
<dependency>
	<groupId>com.octo.android.robospice</groupId>
	<artifactId>robospice-spring-android</artifactId>
	<version>${robospice.version}</version>
</dependency>
```

Please note that you don't need to add the _RoboSpice core_ too, because it is a dependency of _RoboSpice Android Spring module_ and Maven will fetch it for you.

##RoboSpice Google Http Java Client module

Another approach to use RoboSpice for performing REST requests is to use _RoboSpice Google Http Java Client module_. This module is based on [Google HTTP Client Library for Java](http://code.google.com/p/google-http-java-client/). It is intented to be a faster and more light-weight alternative at the Spring Android module. Further informations can be found on [Google Http Java Client module wiki page](https://github.com/octo-online/robospice/wiki/Google-Http-Java-Client-module).  

To use _RoboSpice Google Http Client module_ module just add this dependency to your `pom.xml`file:

```xml
<dependency>
	<groupId>com.octo.android.robospice</groupId>
	<artifactId>robospice-google-http-client</artifactId>
	<version>${robospice.version}</version>
</dependency>
```

Please note that you don't need to add the _RoboSpice core_ too, because it is a dependency of _RoboSpice Google Http Java Client module_ and Maven will fetch it for you.

##Data format and caching

**For Json support via Jackson:**

```xml
<dependency>
	<groupId>org.codehaus.jackson</groupId>
	<artifactId>jackson-mapper-asl</artifactId>
</dependency>	
```

**For Json support via Gson:**

```xml
<dependency>
	<groupId>com.google.code.gson</groupId>
	<artifactId>gson</artifactId>
	<version>${gson.version}</version>
</dependency>
```

**For XML support via XML Simple Serializer:**

```xml
<dependency>
	<groupId>org.simpleframework</groupId>
	<artifactId>simple-xml</artifactId>
	<exclusions>
    	<exclusion>
      		<groupId>xpp3</groupId>
      		<artifactId>xpp3</artifactId>
		</exclusion>
    	<exclusion>
      		<groupId>stax</groupId>
      		<artifactId>stax-api</artifactId>
		</exclusion>
	</exclusions>			
</dependency>
```

**For ORMLite support:**

```
<dependency>
	<groupId>com.j256.ormlite</groupId>
	<artifactId>ormlite-core</artifactId>
</dependency>
<dependency>
	<groupId>com.j256.ormlite</groupId>
	<artifactId>ormlite-android</artifactId>
</dependency>	
```

##What's next?
Browse [our samples](https://github.com/octo-online/RoboSpice-samples) to find out how to use RoboSpice.

If you need any help setting up or using RoboSpice you can reach us on [Google Groups](https://groups.google.com/forum/#!forum/robospice)