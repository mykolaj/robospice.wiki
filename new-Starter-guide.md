You wanna see what RoboSpice looks like in action ? Great ! This is the page you are looking for.

RoboSpice usage 
---------------

Setting up your project
=======================

* [Setup for Maven users](https://github.com/octo-online/robospice/wiki/Setup-for-Maven-users)
* [Setup for Non-Maven users](https://github.com/octo-online/robospice/wiki/Setup-for-Non-Maven-users)

Using RoboSpice
================

To use RoboSpice in your application, there are 4 steps :
* 1 has to be performed once for all requests (creating or just registering the `SpiceService`);
* 1 has to be done for every Activity class (or only once for your project if you use a common base class for all your activities);
* and 2 steps have to be repeated for each requests (creating a request and a listener).

The snippets below have been extracted from [RoboSpice Spring Android module](https://github.com/octo-online/RoboSpice-samples/tree/release/robospice-sample-spring-android).

### Registering the `SpiceService`

In that sample we use a pre-defined SpiceService, `JacksonSpringAndroidSpiceService`. It is suitable for the average needs, but if you need you can customized yourself subclassing it. 

Then add this to your AndroidManifest.xml file :
```xml
<service
    android:name="com.octo.android.robospice.JacksonSpringAndroidSpiceService"
    android:exported="false" />
```

### Spice your activity 

In your activity, or a base class if you use one (preferred), add the following : 

```java
private SpiceManager contentManager = new SpiceManager( JacksonSpringAndroidSpiceService.class );

@Override
protected void onStart() {
    contentManager.start( this );
    super.onStart();
}

@Override
protected void onStop() {
    contentManager.shouldStop();
    super.onStop();
}

private void performRequest( String searchQuery ) {
    TweetsRequest request = new TweetsRequest( searchQuery );
    lastRequestCacheKey = request.createCacheKey();
    contentManager.execute( request, lastRequestCacheKey, DurationInMillis.ONE_MINUTE, new ListTweetsRequestListener() );
}

```

In the example above, you can see that the third argument passed to the `execute()` method is the constant
`DurationInMillis.ONE_MINUTE`.  This means that the request will be saved on cache for one minute.  

If you pass a long value, then it represents the
maximum age in milliseconds of cached data that a `SpiceManager` will accept.  

The constant `DurationInMillis.ALWAYS` used in the above
example indicates that the client never considers a data in cache as expired, regardless of how recent it is.
Data in cache will always be returned, a network call will only be made once.

There is also a constant named `DurationInMillis.NEVER` which means that the data in cache will always be considered expired, regardless of how recent it is. Thus, the `SpiceRequest` will always perform a network call, and you will never get the data in cache.

There are also constants that represent specific time durations, such as `DurationInMillis.ONE_HOUR` and
`DurationInMillis.ONE_WEEK` provided as helpers to write durations in milliseconds.

### Create a request and a listener

You will repeat this step for each different kind of request. Those steps are easy and intuitive :

```java
public class TweetsRequest extends SpringAndroidSpiceRequest< ListTweets > {

    private String keyword;

    public TweetsRequest( String keyword ) {
        super( ListTweets.class );
        this.keyword = keyword;
    }

    @Override
    public ListTweets loadDataFromNetwork() throws Exception {

        Uri.Builder uriBuilder = Uri.parse( "http://search.twitter.com/search.json" ).buildUpon();
        uriBuilder.appendQueryParameter( "q", keyword );
        uriBuilder.appendQueryParameter( "rpp", "20" );
        uriBuilder.appendQueryParameter( "lang", "en" );

        String url = uriBuilder.build().toString();

        return getRestTemplate().getForObject( url, ListTweets.class );
    }

    public String createCacheKey() {
        return "tweets." + keyword;
    }
}
```

As an inner class of your activity, add a `RequestlListener` that will update your UI.
Don't worry about memory leaks, RoboSpice manages your activity life cycle.

```java
private class ListTweetsRequestListener implements RequestListener< ListTweets > {
    @Override
    public void onRequestFailure( SpiceException e ) {
        //Update UI
    }

    @Override
    public void onRequestSuccess( ListTweets listTweets ) {
    	//Update UI
    }
}
```

###POJO classes

In this example, we used the following POJOs to receive a list of Tweets using Json via Jackson : 

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public class ListTweets {

    private List< Tweet > results;

    public List< Tweet > getResults() {
        return results;
    }

    public void setResults( List< Tweet > results ) {
        this.results = results;
    }
}
```

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public class Tweet {
    private String text;

    public String getText() {
        return text;
    }

    public void setText( String text ) {
        this.text = text;
    }
}
```
