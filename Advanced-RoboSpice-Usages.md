This page is dedicated to explain advanced RoboSpice usages. 

How to cancel a request ?
=========================

You can cancel a pending request by either 
1. using the request object itself and cancelling it
2. cancelling a request using its cache key and result type via the spice manager. This is preferred as the cache key can be saved in the onSaveInstanceState bundle.

The first mechanism is hard to put it place on Android as you can loose a request object very easily (during a rotation for instance) but can still be considered in some simple cases (where rotation is blocked for instance).

How to add a listener to a pending requests ?
=============================================

The SpiceManager will let you add a listener to a request if such a request exists by using :
1. spiceManager.addListenerToPendingRequest

This will not execute any request, just add a listener. If no such request exists, it won't do anything.

How to get request's results from cache without triggering any network processing ?
===================================================================================

Use spiceManager.getDataFromCache() using the result type and the cache key as a compound key to identify request's result in the cache.


