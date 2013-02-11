Testing a RoboSpice request is straightforward : 

You can use the Android Testing Framework, and write an integration test to verify your request provides the expected result : 

```java
import android.test.InstrumentationTestCase;
import android.test.suitebuilder.annotation.LargeTest;

import com.octo.android.robospice.request.simple.SimpleTextRequest;

@LargeTest
public class SimpleTextRequestTest extends InstrumentationTestCase {

	private SimpleTextRequest loremIpsumTextRequest;

	@Override
	protected void setUp() throws Exception {
		super.setUp();
		loremIpsumTextRequest = new SimpleTextRequest("http://www.loremipsum.de/downloads/original.txt");
	}

	public void test_loadDataFromNetwork() throws Exception {
		String stringReturned = loremIpsumTextRequest.loadDataFromNetwork();
		assertTrue(stringReturned.startsWith("Lorem ipsum"));
	}

}
```

As you can see, this test is synchronous.

Alternative
-----------

We also recommand a second approach (used internally in our own testing) : the [google mock web server](http://code.google.com/p/mockwebserver/).