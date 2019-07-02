Simulations are annotated test entities which will be executed by test runners and generate load according to their 
implementation (or specification depending on which runner is selected) against an instance under test, iut, e.g a web service. 
So as to create a new simulation entity, create a plain Java object with `@Simulation` annotation: 

```java
@Simulation(name = "Example Simulation")
public class PerformanceTestingExample {
}
```

The simulation above does nothing unless test developer add some scenarios to it. A scenario is a method 
annotated with `@Scenario` and contains the actual implementation of load generator. A simulation 
might have multiple scenarios defined which are run during testing, independently and parallel (with the 1.2.0 this behavior is going to change):

```java
@Simulation(name = "Server-Status Simulation")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class RhinoEntity {

  private static final String TARGET = "http://localhost:8089/api/status";
  private static final String X_REQUEST_ID = "X-Request-Id";
  private static final String AUTHORIZATION = "Authorization";

  private final Client client = ClientBuilder.newClient();

  @Provider(factory = UUIDProvider.class)
  private String uuid;

  @Before
  public void setUp(UserSession us) {
    var simUser = (OAuthUser) userSession.getUser();
    var response = client
            .target(TARGET)
            .request()
            .header(AUTHORIZATION, "Bearer " + simUser.getToken())
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .put();
  }


  @Scenario(name = "Health")
  public void performHealth(Measurement measurement, UserSession userSession) {
    var simUser = (OAuthUser) userSession.getUser();
    var response = client
            .target(TARGET)
            .request()
            .header(AUTHORIZATION, "Bearer " + simUser.getToken())
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .get();

    measurement.measure("Health API Call", String.valueOf(response.getStatus()));
  }

  @After
  public void cleanUp(UserSession userSession) {
    var simUser = (OAuthUser) userSession.getUser();
    var response = client
            .target(TARGET)
            .request()
            .header(AUTHORIZATION, "Bearer " + simUser.getToken())
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .delete();
  }
}
```

The name of the simulation is important. In a performance testing project, it is very likely that 
you will have multiple simulations. Rhino does know which simulation is to be run by the 
simulation name, so they must be unique. 

You can also add an initialisation step by providing a set-up method which is annotated with @Before annotation that is run before every single scenario. It is handy to have a @Before method to allocate some resources, that your scenario might depend upon. As @Before, Rhino also provides an @After annotation, to create clean-up method in which method the resources might be cleaned up. 

## Recording metrics

While simulation is running the test metrics can be collected by recorders. The metrics include the status of the execution and an optional message. Recorder instance will also store the time elapsed by the time method record() on it. Each load generator scenario gets a recorder instance passed as argument, so the metrics can be collected in the recorder. The following example scenario records the service response along with the step name:
 
```java
  @Scenario(name = "Health")
  public void performHealth(Recorder recorder) {

    OAuthUserImpl authUser = null;
    if (user instanceof OAuthUserImpl) {
      authUser = (OAuthUserImpl) user;
    }

    final Client client = ClientBuilder.newClient();
    final Response response = client
        .target("https://your-service/server-status/health")
        .request()
        .header("X-Request-Id", "Rhino-" + uuid)
        .header("X-API-Key", "Your-Key")
        .get();

    recorder.record("Health API Call", response.getStatus());
  }  
```

After the test run, the metrics collected will be used in reports. 

As simulations might have multiple scenarios, a scenario might comprise multiple steps that are 
run sequentially whereas multiple scenarios are run in parallel. After every load generative 
action/or step you may choose to record the metrics for that action. The values of the scenarios 
will be broken down in multiple charts on dashboards: 

```java
  @Scenario(name = "Health")
  public void performHealth(Recorder recorder) {

    OAuthUserImpl authUser = null;
    if (user instanceof OAuthUserImpl) {
      authUser = (OAuthUserImpl) user;
    }

    final Client client = ClientBuilder.newClient();
    final Response response1 = client
        .target("https://your-service/server-status/health")
        .request()
        .header("X-Request-Id", "Rhino-" + uuid)
        .header("X-API-Key", "Your-Key")
        .get();

    recorder.record("Health API Call", response1.getStatus());
    
        final Response response2 = client
            .target("https://your-service/server-status/version")
            .request()
            .header("X-Request-Id", "Rhino-" + uuid)
            .header("X-API-Key", "Your-Key")
            .get();
    
        recorder.record("Version API Call", response2.getStatus());
  }
````

## Simulation logs

The simulation metrics gathered in recorders can be written into simulation log files as flat 
file format. So as to enable simulation logging, you need to add @Logging annotation to the class:

````java
@Simulation(name = "Server-Status Simulation")
@Logging(file = "/var/log/simulation.log", formatter = GatlingLogFormatter.class)
public class PerformanceTestingExample {
  
}
````

Formatter attribute specify the format of the log file you wanto to use. Rhino supports 
GatlingLogFormatter, too so that the Gatling simulation reports can be generated by using Gatling
 tooling. You can omit the formatter parameter to employ the default formatting, however, as of 
 version 1.1.9 there is no tool to generate graphical reports.  In addition, you can write your 
 own formatter by implementing the `LogFormatter` interface and develop your own tooling to create 
 simulation reports.