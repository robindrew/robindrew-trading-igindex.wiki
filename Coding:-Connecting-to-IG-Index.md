
```java
    // First create the credentials
    String apiKey = ...
    String username = ...
    String password = ...
    IgCredentials credentials = new IgCredentials(apiKey, username, password);
    
    // Next create the session
    IgEnvironment environment = IgEnvironment.DEMO;
    IgSession session = new IgSession(credentials, environment);
```