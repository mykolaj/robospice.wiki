This page explains how to set up RoboSpice without for non Maven developers.

If you don't use Maven, but a more traditional configuration for Android, optional dependencies of Maven can be difficult to understand. 

Basically, RoboSpice has only one mandatory depends on Guava right now. Guava can look big (around 1 Mb) and we suggest to use Proguard to shrink it. Proguard will remove all unused parts of Guava in your app in release mode. Once shrinked, this dependency is about a few kilobytes. 

