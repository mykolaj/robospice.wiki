_Old Content, to be changed for Release 1.4.0_
TODO

RoboSpice uses a modular architecture. It offers 3 main modules : 
* robospice-cache that provides caching ;
* robospice the core library ;
* robospice-spring-android to use Spring Android to perform REST requests.

RoboSpice offers 3 jars for those modules, they are very easy to include in your projects.

Moreover, robospice-cache module uses optional dependencies to various librairies depending on the cache formats you use. Those formats can also be used by Spring Android, but they can be different. For instance, you can get POJOs from a Web service using Json and save them to cache as Json...or ORMLite. In this latter case, you will annotate twice your POJO classes, once for Json and once for ORMLite. The [two tweeter examples of the RoboSpice Motivations app](https://github.com/octo-online/robospice/tree/master/robospice-motivations/src/com/octo/android/robospice/motivations/robospice/tweeter) will illustrate the two scenarios.

### Under Maven

Basically, you will want to add the RoboSpice library from maven central using this in your pom.xml file : 

```xml
		<dependency>
			<groupId>com.octo.android.robospice</groupId>
			<artifactId>robospice</artifactId>
			<version>${robospice.version}</version>
		</dependency>
```
If you want to perform REST requests (using spring android), then you will add this instead : 

```xml
		<dependency>
			<groupId>com.octo.android.robospice</groupId>
			<artifactId>robospice-spring-android</artifactId>
			<version>${robospice.version}</version>
		</dependency>
```
Now, you decide what kind of caching format you want to use : 

Use one of these dependencies or a combination of them (versions of dependencies are provided in [the pom file of robospice-parent project](https://github.com/octo-online/robospice/blob/master/pom.xml) :

#### for Json support via Jackson : 

```xml
		<dependency>
			<groupId>org.codehaus.jackson</groupId>
			<artifactId>jackson-mapper-asl</artifactId>
		</dependency>	
```

#### for Json support via Gson : 

```xml
		<dependency>
			<groupId>com.google.code.gson</groupId>
			<artifactId>gson</artifactId>
		</dependency>
```

#### for XML support via XML Simple Serializer : 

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

#### for ORMLite support : 

```xml
        <dependency>
            <groupId>com.j256.ormlite</groupId>
            <artifactId>ormlite-core</artifactId>
        </dependency>
        <dependency>
            <groupId>com.j256.ormlite</groupId>
            <artifactId>ormlite-android</artifactId>
        </dependency>	
```
### Under Eclipse

Add the RoboSpice jars [from the download section](https://github.com/octo-online/robospice/downloads) to your libs folder. Also add the jars of the librairies mentioned above according to the cache formats you want to use. You will also need to add the jars of Guava (below 1.3.0) or Apache Commons IO (after 1.3.0, included).

Use one of these dependencies or a combination of them (versions of dependencies are provided in [the pom file of robospice-parent project](https://github.com/octo-online/robospice/blob/master/pom.xml).

### Under IntelliJ

TODO