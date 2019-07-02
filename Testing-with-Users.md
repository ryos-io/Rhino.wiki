Each Rhino Simulation will be run by a single user, that is supposed to consume the API, which might be logged in beforehand. Rhino 
provides developers with OAuthUserRepository implementation out-of-box to log in users against an 
authorization server to obtain a user token. In this case, the access token can be send as 
Bearer token in Authorization header in load tests scenarios.

You can run load and performance tests without users though. In this case, you just need to omit 
the feeder injection of `@UserFeeder` annotation. Testing without users is handy if you want to 
generate loads for API endpoints like healthcheck which does not require any authentication. 
However, the web services which take on the role as resource server require authenticated users to 
process the requests.

### Testing with Users

If you are testing web services, it is a common pattern that the APIs being tested require users to 
trigger workflows provided by these services. In an enterprise services landscape, the most common 
framework used for Authorization and Authentication is OAuth. Rhino load generator is capable to 
login users and obtain user access token from the authorization server. The OAuth users are 
stored in user repositories from which the framework asks for so many users as it is configured 
in UserFeeder annotation with max attribute:

```java
@Simulation(name = "Sample-Simulation")
public class PerformanceTestingExample {

  @UserFeeder(max = 10, factory = OAuthUserRepositoryFactoryImpl.class)
  private OAuthUser user;
}
```

UserFeeder annotation defines a factory attribute, that you can provide with a factory for user 
repositories. If it is omitted, then the default factory implementation, creates a new instance of 
DefaultUserRepositoryImpl, that generates dummy users for test run:

```java
@Simulation(name = "Sample-Simulation")
public class PerformanceTestingExample {

  @UserFeeder(max = 10)
  private User user;
}
```

### Files as User Sources

The user sources are provided in the properties file depending on the environment (dev, stage, 
prod):

```properties
stage.auth.userSource=classpath:///test_users.csv
```

The classpath user source contains a list of users with username, password and OAuth scope:

```
user;password;scope
```

| Variable  | Description  |
|---|---|
|  user | Username  |
|  pass |  Password |
|  scope | OAuth scope of the user.  |


### User Sessions

A user session is a context shared by scenarios in a simulation. You can pass objects between 
scenarios in user sessions:

```java
@Simulation(name = "Server-Status Simulation")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class BlockingJerseyClientLoadTestSimulation {

  @UserProvider(region = "EU")
  private OAuthUserProvider userProviderEU;

  @Provider(factory = UUIDProvider.class)
  private String uuid;

  @Prepare
  public void prepare() {
    System.out.println("Preparation in progress.");
  }

  @Before
  public void setUp(UserSession us) {
    System.out.println("Before the test with user:" + us.getUser().getUsername());
  }

  @Scenario(name = "Health")
  public void performHealth(Measurement measurement, UserSession userSession) {

    var client = ClientBuilder.newClient();
    final Response response = client
        .target("http://localhost:8089/api/files")
        .request()
        .header("X-Request-Id", "Rhino-" + uuid)
        .get();

    measurement.measure("Health API Call", String.valueOf(response.getStatus()));
  }

  @CleanUp
  public void cleanUp() {
    System.out.println("Clean-up in progress.");
  }

  @After
  public void after(UserSession us) {
    System.out.println("Clean up the test with user:" + us.getUser().getUsername());
  }
}

```


### Please note that:

* Do not use a header line in your CSV file.
* The file should contain the number of users required by the load test. The number of test users is to be set in **@UserFeeder** annotation in your simulations. 

The default user provider searches for CSV file in your project's classpath. You still need to configure the path in rhino.properties:

```properties
{env}.auth.userSource=classpath:///test_users.csv
```
