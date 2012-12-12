This page explains how to set up RoboSpice without Maven for non-Maven developers.

If you don't use Maven, but a more traditional configuration for Android, optional dependencies of Maven can be difficult to understand.

Here is the structure of the RoboSpice modules, \\- means "depends on", (*) means "mandatory" :
`com.octo.android.robospice:robospice-spring-android:jar       `

`\- com.octo.android.robospice:robospice:jar (*)     `

`\--- com.octo.android.robospice:robospice-cache:jar (*)  `

Then, RoboSpice has also some external dependencies. You will need to download jars (listed below) and **put them in your libs folder**. Beware, without maven, you will need to download manually not only the library jars but also their dependencies.

At the moment there are two mandatory dependencies: `Apache Commons IO` and `Apache Commons Lang`. 

If you setup RoboSpice without Maven, you have to download manually Apache Commons IO'jar [here](http://search.maven.org/#browse%7C1036883079) and Apache Commons Lang'jar [here](http://search.maven.org/#browse%7C453949260). The version to use is given as a property inside [the parent pom.xml file of RoboSpice](https://github.com/octo-online/robospice/blob/master/pom.xml).

Those jars are lightweight but you can still shrink the total size of you apk using Proguard. The wiki page: [Proguard configuration for RoboSpice projects](https://github.com/octo-online/robospice/wiki/Proguard-configuration-for-RoboSpice-projects) helps you to setup it when using RoboSpice.

The RoboSpice cache module (robospice-cache) offers different **optional** dependencies. You should not import all of them but only the dependencies you need. For instance if you use Jackson, then add Jackson'jar (and all its dependencies) to you libs folder. The version of these optional dependencies are given as properties inside [the parent pom.xml file of RoboSpice](https://github.com/octo-online/robospice/blob/master/pom.xml).

This applies to :

 * Jackson (available [here](http://search.maven.org/#browse%7C415475275))
 * Gson (available [here](http://search.maven.org/#browse%7C472424538))
 * Simple XML Serializer (available [here](http://search.maven.org/#browse%7C1682858117))
 * OrmLite  (available [here](http://search.maven.org/#browse%7C-373619153))
 
In the same way, you can use one of the REST modules of RoboSpice. In that case, you must add the associated librairies jars to your libs folder (and their dependencies). This applies to : 

 * For robospice-spring-android, Spring Android is necessary (available [here](http://search.maven.org/#browse%7C628344209))
 * For robospice-google-http-client, Google Http Client is necessary (available [here](http://search.maven.org/#browse%7C187364359))

If you are not famililar with Maven, you can still install it, clone RoboSpice GitHub repo and type the command in the parent folder of RoboSpice : 

    mvn dependency:tree 

You will see all dependencies of each dependency of RoboSpice, with their version numbers.