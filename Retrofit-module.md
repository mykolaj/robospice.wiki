Based on [Retrofit](https://github.com/square/retrofit).

The Retrofit module provides support for : 
* data formats : JSON via Gson
* caching the results of _SpiceRequest_ in this formats
* pre-setup _SpiceService_ subclasses
* 2 Classes that easy writing Retrofit requests

A sample for this module is available in [RoboSpice samples repository on GitHub](https://github.com/octo-online/RoboSpice-samples).

Basically, a _RetrofitSpiceService_ will have the ability to provide every _RetrofitSpiceRequest_ with a Retrofit RESTAdapter to ease creating REST requests and transforming them into POJOs.

 We believe this module to be easier to use than SpringAndroid and, anyhow interesting from a design point of view.