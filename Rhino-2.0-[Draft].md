> **Work in progress** We are currently working in the second major release of Rhino. This page will get updated.

Rhino Load and Performance Testing Framework is Rhino's one of the sub-project and an SDK which enables developers to write load and performance tests in JUnit style. With annotation based development model, the load test developers can provide the framework with metadata required for running tests. The Rhino is developed under Apache 2.0.

<p align="center">
<img src="http://ryos.io/static/integration.jpg" width="640"/>
</p>

With Influx DB and Grafana Integration, you can also monitor the current load testing and watch how services under test behaves under certain load pattern.  

# Table of Contents

* [Getting started](#)
  * [Prerequisites](#)
  * [Creating your first project](#)
  * [Your first Simulation](#)
  * [Building the Docker container](#)
* [Simulations](#)
  * [Simulation life-cycle](#)
* [Load DSL](#)
  * [Get started with DSL](#)
  * [Runners](#)
  * [Load specs](#)
* [Providers](#)
  * [Built-in providers](#)
  * [Creating custom providers](#)
* [Configuration and simulation set-up](#)
  * [Manage environments](#)
  * [Cross-region tests](#)
  * [Ramp-up and throttling](#)
* [Authentication and authorization](#)
  * [User authentication and access tokens](#)
  * [Service-to-service authentication and service tokens](#)
  * [Customizing authentication framework](#)
* [Measurements](#)
* [Reporting](#)
* [Rhino Extensions](#)
  * [Grafana](#)


# Getting started

The goal of this document is provide a comprehensive guide for test developers who want to write load and performance tests by using Rhino testing framework.

### Prerequisites


Before you get started:

* Rhino framework is compiled with JDK 11. So, the dependencies attached to your project must be compatible with JDK 11. 

* Rhino projects are built as Docker containers, so you will need Docker installed on your computer to be able to test your simulations.

### What is Rhino ?

Rhino Load and Performance Testing Framework is a sub-project of the Rhino umbrella project and an SDK which 
enables developers to write load and performance tests in JUnit style. With annotation 
based development model, the load test developers can provide the framework with metadata required for running tests. The Rhino is developed under Apache 2.0. 


### Creating your first project

You can create Rhino projects by using Rhino Archetype. The Maven Archetype project allows 
developers to create new Rhino performance testing projects from the scratch:

```bash
$ mvn archetype:generate \
  -DarchetypeGroupId=io.ryos.rhino \
  -DarchetypeArtifactId=rhino-archetype \
  -DarchetypeVersion=2.0.0 \
  -DgroupId=com.acme \
  -DartifactId=my-foo-load-tests
```

For the groupId, you need to set your project's groupId, that is specific to your project and organization e.g `com.yourcompany.testing` and the 
artifactId is some artifact id used to identify your project e.g `my-test-project`. 
After entering the mvn command above, the project will be created by Maven which can be imported into IDE. 

You may choose to create a Rhino project without using the Rhino archetype. In this case, you can add the Rhino core dependency into your Maven project:

```xml
<dependency>
  <groupId>io.ryos.rhino</groupId>
  <artifactId>rhino-core</artifactId>
  <version>2.0.0</version>
</dependency>
```

[rhino-hello-world](https://github.com/ryos-io/Rhino/tree/master/rhino-hello-world) located in the project's root, might be a good starting point if you want to play around. 

### Writing your first Simulation

Rhino projects do consist of a main-method to run simulations and simulation 
entities which are annotated with Rhino annotations. An example application might look as follows: 

```java
import io.ryos.rhino.sdk.Simulation;

public class Rhino {

    private static final String PROPS = "classpath:///rhino.properties";
    private static final String SIM_NAME = "Server-Status Simulation";

    public static void main(String ... args) {
        Simulation.create(PROPS, SIM_NAME).start();
    }
}
```

`Simulation` is the load testing controller instance which requires a configuration file in the classpath ( therefore `classpath://<absolute path to configuration file>` prefix is important) and the name of the simulation to be run. You can also put the properties file outside of the classpath e.g somewhere on your disk: "file:///home/user/rhino.properties"


The name of the simulation must match the name, set in Simulation annotation so that the Simulation controller can locate the Simulation entity:

```java
@Simulation(name = "Server-Status Simulation")
public class RhinoEntity {

  private static final String TARGET = "http://localhost:8089/api/status";
  private static final String X_REQUEST_ID = "X-Request-Id";
  
  private Client client = ClientBuilder.newClient();

  @Provider(factory = UUIDProvider.class)
  private UUIDProvider uuidProvider;

  @Dsl(name = "Health")
  public LoadDsl performHealth() {
    return Start
        .dsl()
        .run(http("Health API Call")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .endpoint(TARGET)
            .get()
            .saveTo("result"));
  }
}
```

In the example above, we mark the simulation entity with `@Simulation` annotation with a unique name attribute. The simulation entity is a container for the DSL methods which are run by the Rhino runtime and annotated with @DSL annotation. Each DSL method must have a name which is used in performance measurements and reporting, so the DSL method takes the name "Health" for healthcheck test. In the example, the framework materializes the DSL into reactive components of a streaming pipeline which generates a synthetic load against an instance under test.

The properties file does contain application configuration like, in which package the framework should search for Simulation entities. A simple **rhino.properties** might look as follows:

```properties
# Where to find simulations
packageToScan=io.ryos.rhino.sdk.simulations

# Number of threads will be used to run scenarios.
runner.parallelisim=1

# Http client configurations
http.maxConnections=10
http.readTimeout=15000

# node name
node=docker-dev
```

Please refer to [Configuration](https://github.com/bagdemir/rhino/wiki/Configuration) for detailed list of available configuration options. 

Once the your simulation entity is created, you can run the simulation by running the main() - method.

The project is in its early development stage. Please feel free to join the community, use Rhino in your load test projects and create issues on [Github](https://github.com/ryos-io/Rhino/). We appreciate your contributions on the project.

# Simulations 

Simulations are annotated test entities which will be executed by test runners and generate synthetic load depending on their 
implementation against an instance under test e.g a web service. 
So as to create a new simulation entity, create a plain Java object with [@Simulation](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Simulation.html) annotation: 

```java
@Simulation(name = "Example Simulation")
public class PerformanceTestingExample {
}
```

The simulation above does nothing unless test developer add some *DSLs* methods into it. 

A **Simulation** entity starts with [@Simulation](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Simulation.html) annotation with a name attribute, that indicates which test to run, and at the same time identifies the simulation in reporting. The name must be unique. The [@Simulation](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Simulation.html) annotation is followed by [@UserRepository](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserRepository.html):

```java
@Simulation(name = "Reactive Monitor Test")
public class ReactiveMonitorWaitSimulation {

  private static final String FILES_ENDPOINT = getEndpoint("files");
  private static final String MONITOR_ENDPOINT = getEndpoint("monitor");
  private static final String X_REQUEST_ID = "X-Request-Id";
  private static final String X_API_KEY = "X-Api-Key";

  @UserProvider(region = "US")
  private OAuthUserProvider userProvider;

  @Provider(clazz = UUIDProvider.class)
  private UUIDProvider uuidProvider;

  @Dsl(name = "Upload File")
  public LoadDsl uploadAndWaitLoadTest() {
    return Start.dsl()
        .run(http("Upload")
            .header(session -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .upload(() -> file("classpath:///test.txt"))
            .endpoint(session -> FILES_ENDPOINT)
            .put()
            .saveTo("result"))
        .run(http("Monitor")
            .header(session -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(session -> MONITOR_ENDPOINT)
            .get()
            .saveTo("result")
            .retryIf(response -> response.getStatusCode() != 200, 2)
            .cumulative());
  }
}
```

The name of the simulation is important. In a performance and load testing project, probably 
you would create multiple simulations so Rhino does need to know once it starts which simulation is to be run by the simulation name provided, so they must be unique. DSL methods which are annotated with `@Dsl` annotation, will be materialised into reactive components, so you will not need to control the parallelization level since the reactive framework will take care about it for you. More about [Load DSL](https://github.com/ryos-io/Rhino/wiki/Reactive-Tests-and-Load-DSL).

### Users in Simulations

The framework streams [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) instances as tokens through the load generation loop. It creates a new [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) for each user and let them loop through the load generation cycle. Load generation cycle consists of user created scenarios which are executed with the [UserSession](https://github.com/ryos-io/Rhino/wiki/Sessions). Once all scenarios are executed in the load generation cycle, the framework starts from the beginning with a new user session. 

User sessions are also contextual object which can be used to store data to share among scenarios. After a loop completes, the user session will be discarded and for the next loop a fresh instance will be created. 

<p align="center">
  <img src="http://ryos.io/static/load_loop.jpg" />
</p>

The prepare and clean-up steps will be run for each user right before the simulation starts, and after the simulation completes. Prepare and clean-up steps are handy if you want to set up simulations and clean up resources after the simulation.

Your test scenarios might not require any users, in this case the framework creates synthetic users under the hood to make the load generation loop run. 

### Scenarios vs. DSL

> **_NOTE_**: The Scenario-mode is the default one unless you explicitly set the reactive runner `ReactiveHttpSimulationRunner`. In order to use the DSL mode, you need to add the `@Runner` annotation with the runner instance `ReactiveHttpSimulationRunner` to your Simulation class. 

Scenarios are default load testing instances in Rhino load testing framework. In addition to Scenarios, load tests can be written in terms of a domain-specific language which is Load DSL.  DSLs describe how the load will be generated against an instance under test. DSL methods are annotated with `@Dsl` whereas the scenarios with `@Scenario` annotation. The main difference is that the DSL methods are called just once to evaluate the DSL described in the method, the framework will then materialize the DSL into reactive components. However, `@Scenario` methods will be run every time the framework needs to generate load. 

```java
  @Scenario(name = "Foo")
  public void runFooTest(Measurement measurement, UserSession userSession) {
   /*
    your code generating load.
    */
    measurement.measure("My API Call", "200");
  }
```

A scenario method is structured in two parts, load generating lines and a measurement line, so that the scenario is able to report how long the load generating part took. If you want not to report, so you can omit the measurement part. 

A DSL method looks a bit different: 

```java
  @Dsl(name = "Upload File")
  public LoadDsl singleTestDsl() {
    return Start
        .dsl()
        .run(http("Upload")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .upload(() -> file("classpath:///test.txt"))
            .endpoint((c) -> FILES_ENDPOINT)
            .put()
            .saveTo("result"))
        .run(http("Monitor")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint((c) -> MONITOR_ENDPOINT)
            .get()
            .saveTo("result")
            .retryIf((httpResponse) -> httpResponse.getStatusCode() != 200, 2));
  }
```

The method returns a [LoadDsl](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/LoadDsl.html) instance describing how load will be generated. To enable DSL mode you need to add the `@Runner` annotation with the runner instance `ReactiveHttpSimulationRunner`: 

```java
@Simulation(name = "Reactive Test", durationInMins = 1)
@Runner(clazz = ReactiveHttpSimulationRunner.class)
public class ReactiveBasicHttpGetSimulation {
    // your simulation implementation
}
```

If you omit the `Runner` annotation then the default mode is the Scenario-mode. 

> **_NOTE_**: The reactive runner and the Load DSL is still in Beta. Mehr information on [LoadDSL](https://github.com/ryos-io/Rhino/wiki/Reactive-Tests-and-Load-DSL).

### Preparing and Cleaning up

You can also add an initialisation step by providing a set-up method which is annotated with `@Before` annotation that is run before every scenario in every loop. It is handy to have a `@Before` method to allocate some resources, that your scenario might depend upon. Like `@Before` the Rhino framework also provides an `@After` annotation is used to clean-up resources. `@After` method is run after every scenario method. 

```java
  @Before
  public void setUp(UserSession session) {
    userSession.add("number", 1);
  }

  @Scenario(name="Increment")
  public void scenario(UserSession session) {
    var newNumber = userSession. <Integer> get("number").map(n -> n+1).orElse(0);
    userSession.add("number", newNumber);
  }

  @After
  public void tearDown(UserSession session) {
    userSession. <Integer> get("number").ifPresent(n -> System.out.println(n));
  }
```

You can also use [UserSession](https://github.com/ryos-io/Rhino/wiki/Sessions) object to pass information to the scenarios/or DSLs. In the example above, we use the before method to initialise an Integer-object which we increment in scenario and update the value in UserSession, and then we finally recall the value in after()-method.

In addition to `@Before` and `@After` the framework also provides `@Prepare` and `@CleanUp` static methods to prepare the simulation and clean up resources after simulation:

```java
  @Prepare
  public static void prepare(UserSession userSession) {
    var webTarget = client.target("http://localhost:8080/my-resource");
    var invocationBuilder = webTarget.request(MediaType.APPLICATION_JSON);
    Response response = invocationBuilder.post(Entity.entity(employee, MediaType.APPLICATION_JSON));
  }

  @CleanUp
  public static void cleanUp(UserSession userSession) {
    var webTarget = client.target("http://localhost:8080/my-resource");
    var invocationBuilder = webTarget.request(MediaType.APPLICATION_JSON);
    Response response = invocationBuilder.delete();
  }
```

with **DSL** :

```java
  @Prepare
  public static LoadDsl prepare() {
    return Start.dsl()
        .run(http("Create Resource")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .auth()
            .endpoint("http://myservice/foo.txt")
            .upload(() -> file("file:///home/me/foo.txt"))
            .put()
            .saveTo("result", Scope.SIMULATION));
  }

  @CleanUp
  public static LoadDsl cleanUp() {
    return Start.dsl()
        .run(http("Clean-up Resource")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .auth()
            .endpoint("http://myservice/foo.txt")
            .delete();
  }
```
 
Please pay attention to that the prepare and clean-up methods are static ones. They will be executed once in simulation and for every user. Therefore, the information added into [UserSession](https://github.com/ryos-io/Rhino/wiki/Sessions) can not be used in generation loop i.e in scenario method since after every load generation cycle the user session will be cleaned up. If you have data to be initialised in Prepare-method and to make it available during the simulation, you need to use the global session, that is [SimulationSession](https://github.com/ryos-io/Rhino/wiki/Sessions) which is available during the Simulation. 