Simulations are annotated test entities which will be executed by test runners and generate synthetic load depending on their 
implementation (or specification, if reactive Rhino is used) against an instance under test e.g a web service. 
So as to create a new simulation entity, create a plain Java object with `@Simulation` annotation: 

```java
@Simulation(name = "Example Simulation")
public class PerformanceTestingExample {
}
```

The simulation above does nothing unless test developer add some scenarios to it. A scenario is a method 
annotated with `@Scenario` and contains the actual load generator implementation. A simulation 
might consist of multiple scenarios which are sequentially executed during simulation:

```java
@Simulation(name = "Server-Status Simulation")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class RhinoEntity {

  private final Client client = ClientBuilder.newClient();

  @Provider(factory = UUIDProvider.class)
  private String uuid;

  @Before
  public void setUp(UserSession userSession) {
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

The name of the simulation is important. In a performance and load testing project, probably 
you will have multiple simulations. Rhino does need to know once it starts which simulation is to be run by the 
simulation name provided, so they must be unique. 

You can also add an initialisation step by providing a set-up method which is annotated with `@Before` annotation that is run before every single scenario. It is handy to have a `@Before` method to allocate some resources, that your scenario might depend upon. As `@Before`, Rhino also provides an `@After` annotation, to create clean-up method in which method the resources might be cleaned up. 