#Setup for Maven users

##Using RoboSpice core only 

```xml
<properties>
    <robospice.version>x.y.z</robospice.version>
</properties>

<dependency>
	<groupId>com.octo.android.robospice</groupId>
	<artifactId>robospice</artifactId>
	<version>${robospice.version}</version>
</dependency>
```
Latest version of RoboSpice can be found on [maven central](http://search.maven.org/#search%7Cga%7C1%7Crobospice).


## Spring Android module
 
 The [Spring Android module wiki page](https://github.com/octo-online/robospice/wiki/Spring-Android-module) details the goal of this module.

To use it under maven add this dependency to your `pom.xml` file:

```xml
<properties>
    <robospice-spring-android.version>x.y.z</robospice-spring-android.version>
</properties>

<dependency>
	<groupId>com.octo.android.robospice</groupId>
	<artifactId>robospice-spring-android</artifactId>
	<version>${robospice-spring-android.version}</version>
</dependency>
```

The RoboSpice Spring Android module uses [3 optional dependencies](https://github.com/octo-online/robospice/blob/master/extensions/robospice-spring-android-parent/pom.xml) for persistence : 

* using jackson

```xml
<dependency>
   <groupId>org.codehaus.jackson</groupId>
   <artifactId>jackson-mapper-asl</artifactId>
   <version>${spring-android.jackson.version}</version>
</dependency>
```

* using gson 

```xml
<dependency>
   <groupId>com.google.code.gson</groupId>
   <artifactId>gson</artifactId>
   <version>${spring-android.gson.version}</version>
</dependency>
```

* using XML Serializer, you will need to add exclusions

```xml
<dependency>
   <groupId>org.simpleframework</groupId>
   <artifactId>simple-xml</artifactId>
   <version>${simplexmlserializer.version}</version>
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

##RoboSpice Google Http Java Client module

 The [Google Http Java Client module wiki page](https://github.com/octo-online/robospice/wiki/Google-Http-Java-Client-module) details the goal of this module.

To use it under maven add this dependency to your `pom.xml` file:

```xml
<dependency>
	<groupId>com.octo.android.robospice</groupId>
	<artifactId>robospice-google-http-client</artifactId>
	<version>${robospice-google-http-client.version}</version>
</dependency>
```

The RoboSpice Google Http Java Client module uses [3 optional dependencies](https://github.com/octo-online/robospice/blob/master/extensions/robospice-google-http-client-parent/pom.xml) for persistence : 

* using jackson 1, you will need to add exclusions

```xml
<dependency>
    <groupId>com.google.http-client</groupId>
    <artifactId>google-http-client-jackson</artifactId>
    <version>${google.http.client.version}</version>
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

* using jackson 2, you will need to add exclusions

```xml
<dependency>
    <groupId>com.google.http-client</groupId>
    <artifactId>google-http-client-jackson2</artifactId>
    <version>${google.http.client.version}</version>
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

* using gson, you will need to add exclusions

```xml
<dependency>
    <groupId>com.google.http-client</groupId>
    <artifactId>google-http-client-gson</artifactId>
    <version>${google.http.client.version}</version>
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

## ORMLite module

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