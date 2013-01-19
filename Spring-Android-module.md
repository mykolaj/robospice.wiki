[Spring Android](http://www.springsource.org/spring-android) is a library that makes it easy to perform REST requests and communicate with web services using POJOs. 

The RoboSpice Spring Android module provides support for : 
* all supported network data format of Spring Android : JSON (via Gson/Jackson) and XML
* persistence of the results of _SpiceRequest_ in these formats
* pre-setup _SpiceService_ subclasses

A sample for this module is available in [RoboSpice samples repository on GitHub](https://github.com/octo-online/RoboSpice-samples).

Basically, a _SpringAndroidSpiceService_ will have the ability to provide every _SpringAndroidSpiceRequest_ with a Spring Android Rest Template to ease creating REST requests and transforming them into POJOs.