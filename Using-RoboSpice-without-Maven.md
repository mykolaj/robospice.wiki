This page explains how to set up RoboSpice without for non Maven developers.

If you don't use Maven, but a more traditional configuration for Android, optional dependencies of Maven can be difficult to understand. 

Basically, RoboSpice has only one mandatory depends on Guava right now. Guava can look big (around 1 Mb) and we suggest to use Proguard to shrink it. Proguard will remove all unused parts of Guava in your app in release mode. Once shrinked, this dependency is about a few kilobytes. The wiki page : [Proguard configuration for RoboSpice projects](https://github.com/octo-online/robospice/wiki/Proguard-configuration-for-RoboSpice-projects) helps you to setup Proguard when using RoboSpice.

If you setup RoboSpice without Maven, you have to download Guava'jar. The version of Guava to use is given as a property inside [the parent pom.xml file of RoboSpice](https://github.com/octo-online/robospice/blob/master/pom.xml).

The RoboSpice cache module offers different **optional** dependencies. You should not import all of them but only the dependencies you need. For instance if you use Jackson, then add Jackson'jar (and all its dependencies) to you libs folder.  The version of these optional dependencies are given as properties inside [the parent pom.xml file of RoboSpice](https://github.com/octo-online/robospice/blob/master/pom.xml).

This applies to :

 * Jackson
 * Gson
 * Simple XML Serializer
 * OrmLite 
 
In the same way, you can use one of the REST modules of RoboSpice. In that case, you must add the associated librairies jars to your libs folder (and their dependencies). This applies to : 

 * Spring Android
 * Google Http Client

If you are not famililar with Maven, you can still it install it, clone RoboSpice GitHub repo and issue the command in the parent folder of RoboSpice : 

    mvn dependency:tree 

You will see all dependencies of each dependency of RoboSpice, with their version numbers.
