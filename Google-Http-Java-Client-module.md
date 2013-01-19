Based on [Google Http Java Client](https://code.google.com/p/google-http-java-client/) for Android. 

It provides support for : 
* network data formats supported by Google Http Java Client : JSON/XML/Protobuf via Gson/Jackson 1 & 2
* persistence the results of _SpiceRequest_ in this formats
* pre-setup _SpiceService_ subclasses

A sample for this module is available in [RoboSpice samples repository on GitHub](https://github.com/octo-online/RoboSpice-samples).

Basically, a _GoogleHttpClientSpiceService_ will have the ability to provide every _GoogleHttpClientSpiceRequest_ with a Google Http Java Client HttpRequestFactory to ease creating REST requests and transforming them into POJOs.

We believe this module to be faster and more light-weight than the Spring Android module.