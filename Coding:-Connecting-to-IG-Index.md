
```java
// First create the credentials
String apiKey = ...
String username = ...
String password = ...
IgCredentials credentials = new IgCredentials(apiKey, username, password);

// Next create the session
IgEnvironment environment = IgEnvironment.DEMO;
IgSession session = new IgSession(credentials, environment);

// The REST service provides access to the IG Index REST API
IIgRestService rest = new IgRestService(session);

// The trading platform is an implementation of the ITradingPlatform from the core API
IgTradingPlatform platform = new IgTradingPlatform(rest);

// The streaming service provides access to the IG Index Streaming API
IStreamingService streaming = platform.getStreamingService();

// Before you execute any commands on the REST or Streaming services, you must login!
rest.login();
```