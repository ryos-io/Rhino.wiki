

## Table of Contents

* [Getting started with Rhino Load and Performance Testing Framework](#)
  * [What you need](#)
  * [Creating your first project](#)
  * [Your first Simulation](#)
  * [Building a deployable artifact](#)
* [Simulations](#)
  * [Understanding simulation life-cycle](#)
  * [Users in Simulations](#)
  * [Session Management: Storing objects in sessions](#)
* [Load DSL: A DSL to write Load and Performance Test in Java](#)
  * [Get started with DSL](#)
  * [Runners](#)
  * [Load Specs](#)
    * [HttpSpec: Describe your HTTP requests](#)
    * [SomeSpec: Execute an arbitrary code](#)
* [Providers](#)
  * [Built-in providers](#)
  * [Creating custom providers](#)
* [Configuration and simulation set-up](#)
  * [Managing multiple environments](#)
  * [Cross-region tests](#)
  * [Ramp-up and throttling](#)
  * [List of configurations](#)
* [Authentication and authorization](#)
  * [User authentication and access tokens](#)
  * [Service-to-service authentication and service tokens](#)
  * [Customizing authentication framework](#)
  * [Storing User and Service Credentials in Vault](#)
* [Measurements](#)
  * [Cumulative measurements](#)
  * [Disabling measurements](#)
* [Reporting](#)
  * [Using Gatling to create reports](#)
* [Rhino Extensions](#)
  * [Grafana](#)





## Getting Started

The goal of this document is to provide a comprehensive guide for test developers who want to write load and performance tests in Java by using Rhino Load and Performance Testing framework and to deploy them as Docker containers to the load testing environment. 

Rhino Load and Performance Testing Framework is Rhino's one of the sub-project and an SDK which enables developers to write load and performance tests in JUnit style. With the annotation-based development model, load test developers are expected to provide metadata to the framework which is required to define a load simulation. A simulation is an entity holding the information about the test, that is then materialized into a runnable load testing artifact in runtime. 

During load testing, Rhino collect load metrics and writes them into the stdout so you can follow the progress at the same time. In addition to that, with InfluxDB and Grafana support, you can store load metrics of runnings simulation in the time series database and monitor the running load testing session on Grafana, in real-time.



<p align="center">
<img src="http://ryos.io/static/integration.jpg" width="640"/>
</p>





### What you need, before you start


Before you get started, 

* Rhino framework is compiled with JDK 11. So, the dependencies attached to your project must be compatible with JDK 11. 

* Rhino projects are built as Docker containers, so you will need Docker installed on your computer to be able to test your simulations.

### What is Rhino ?

Rhino Load and Performance Testing Framework is a sub-project of the Rhino umbrella project and an SDK which enables developers to write load and performance tests in JUnit style. With annotation-based development model, the load test developers can provide the framework with metadata required for running tests. The Rhino is an open source project and it is developed under Apache 2.0. 


### Creating your first project

Rhino Load and Performance Testing projects are plain Maven projects with Rhino dependencies defined in the POM files. You can create a new project by creating a simple Maven project and add required dependencies manually into your POM file or more convenient way, is simply by running Rhino Maven archetype. The Maven Archetype allows developers to create a new project without building up one from the scratch:

```bash
$ mvn archetype:generate \
  -DarchetypeGroupId=io.ryos.rhino \
  -DarchetypeArtifactId=rhino-archetype \
  -DarchetypeVersion=2.0.0 \
  -DgroupId=com.acme \
  -DartifactId=my-foo-load-tests
```

In the example above, for the groupId you need to set your project's groupId which is an identifier specific to your Maven project and organization e.g `com.yourcompany.testing` and the artifactId is some artifact id used by your project to identify the artifact e.g `my-test-project`. After hitting the Maven command above in your terminal, the project will be created automatically which can be imported into your IDE. 

You may choose to create a Rhino project without using the Rhino archetype. In this case, it is required to add the Rhino core dependency into your Maven project, manually:

```xml
<dependency>
  <groupId>io.ryos.rhino</groupId>
  <artifactId>rhino-core</artifactId>
  <version>2.0.0</version>
</dependency>
```


Please note that [rhino-hello-world](https://github.com/ryos-io/Rhino/tree/master/rhino-hello-world) located in the project's root, might be a good starting point if you want to play around with the project. It includes a baseline set-up to build your custom simulation upon. 

### Writing your first Simulation

Rhino projects are plain Java applications and consist of a Java main()-method to run simulations and simulation entities which are annotated with Rhino annotations. An example application might look as follows: 

```java
import io.ryos.rhino.sdk.Simulation;

public class Rhino {

    private static final String PROPS = "classpath:///rhino.properties";
    private static final String SIM_NAME = "Server-Status Simulation";

    public static void main(String ... args) { 
        Simulation.create(PROPS, MySimulation.class).start(); ❶
    }
}
```

❶ *Simulation* is the load testing controller which takes an absolute path to configuration file as parameter (in the example above, the properties file is in the classpath, therefore `classpath://<absolute path to configuration file>`) and the class type of the simulation which is to be run. Alternatively, you can put the properties file outside of the classpath e.g somewhere on your disk: "*file:///etc/init.d/rhino.properties*". The Java properties file contains application configuration, that is needed to run the load testing application. A minimal **rhino.properties** might look as follows:

```properties
# Where to find simulations
packageToScan=io.ryos.rhino.sdk.simulations

# Number of threads will be used to run scenarios.
runner.parallelisim=1

# Http client configurations
http.maxConnections=10
http.readTimeout=15000

# Node name
node=docker-dev
```

Please refer to [Configuration](https://github.com/bagdemir/rhino/wiki/Configuration) section for the complete list of available configuration options. 


Let us have a look at a Simulation example:

```java
@Simulation(name = "Server-Status Simulation") ❶
public class RhinoEntity {

  private static final String TARGET = "http://localhost:8089/api/status";
  private static final String X_REQUEST_ID = "X-Request-Id";
  
  private Client client = ClientBuilder.newClient();

  @Provider(factory = UUIDProvider.class)
  private UUIDProvider uuidProvider;

  @Dsl(name = "Health") ❷
  public LoadDsl performHealth() {
    return Start.dsl() ❸
        .run(http("Health API Call") ❹
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .endpoint(TARGET)
            .get()
            .saveTo("result"));
  }
}
```

In the example above, ❶ we mark the simulation entity with `@Simulation` annotation with a unique name attribute. ❷ The simulation entity is a container for the DSL methods which are materialized and run by the Rhino runtime and annotated with @Dsl annotation. Every DSL method must have a unique name which is used in performance measurements and reporting e.g the DSL method above is called "Health" for healthcheck load test and must return a LoadDsl instance. ❸ To create a new Load DSL instance you use  chained method calls ❹ of *runners* e.g by calling run() method, which takes Spec instances as parameter. By using Specs you can define, for instance, how an HTTP request look like, that is made during the load testing session. 

### Creating a deployable artifact

A Docker container is the artifact you will get if you run the Maven package goal:

```shell
mvn -e clean install
```

After building the docker artifact, you can run with CLI: 

```shel
docker run -it your-project:latest
```




## Simulations 

Simulations are annotated test entities which will be executed by test runners and generate synthetic load depending on their implementation against an instance under test e.g a web service. 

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

### Simulation life-cycle

The framework streams [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) instances as tokens through the load generation loop. It creates a new [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) for each user and let them loop through the load generation cycle. Load generation cycle consists of user created scenarios which are executed with the [UserSession](https://github.com/ryos-io/Rhino/wiki/Sessions). Once all scenarios are executed in the load generation cycle, the framework starts from the beginning with a new user session. 

User sessions are also contextual object which can be used to store data to share among scenarios. After a loop completes, the user session will be discarded and for the next loop a fresh instance will be created. 

<p align="center">
  <img src="http://ryos.io/static/load_loop.jpg" />
</p>

The prepare and clean-up steps will be run for each user right before the simulation starts, and after the simulation completes. Prepare and clean-up steps are handy if you want to set up simulations and clean up resources after the simulation.

Your test scenarios might not require any users, in this case the framework creates synthetic users under the hood to make the load generation loop run. 

#### Preparing and Cleaning up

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


### Sessions

Sessions are contextual objects to keep state during scenario and simulation executions. Sessions are used to share data between scenarios/or DSLs if ReactiveSimulationRunner is used. There are two implementations of sessions:

#### User Sessions

Rhino creates [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) instances as tokens to loop through the load generation pipeline to generate load. The framework creates a new UserSession for each user. It lets UserSession instances stream through the load generation loop. Load generation loop consists of user created scenario methods which are executed for the active UserSession. Once all scenarios are executed, the framework starts from the beginning with a new token, so the UserSession instance will be discarded. 

User sessions are contextual object which can be used to store data to share among scenario methods. In non-reactive mode (scenario mode), a simulation might contain multiple scenario methods in its scope. The scenario methods will then be executed sequentially by the framework while passing the user session instances as method arguments. This will give test developers the opportunity to add some object into the sessions context where the next scenarios are able to pick up from:

```java
  @Scenario(name = "Scenario 1")
  public void performScenario1(Measurement measurement, UserSession session) {
      session.add("variable", 1);
  }

  @Scenario(name = "Scenario 2")
  public void performScenario2(Measurement measurement, UserSession session) {
      session.get("variable").ifPresent(var -> out.println(var));
  }

```

A new session instance will be created every time a testing cycle is started. Once all scenarios executed, the session and its state will be discarded. For the next turn, a newly created sessions instances will be instantiated. If you want to keep a state during the whole simulation execution, [simulation session](https://github.com/ryos-io/Rhino/wiki/Sessions#simulation-sessions) is the right place to retain the data. 

Sessions contain also information about the user:

```java
  userSession.getUser();
```

#### Simulation Sessions

Simulation session is a contextual object to store information during the simulation's lifetime. In contrast to the user sessions, the data stored in the simulation session is available during the testing session. It is accessible through user session instances which are injected into the scenario methods: 

```java
   userSession.getSimulationSession()
```

Simulation session is handy if you want to prepare the simulation with `@Prepare` methods. The prepare steps are executed exactly once for each user. It gives developers the opportunity to prepare user's test workflow, e.g upload a file into user's storage: 

```java
  @Prepare
  public static LoadDsl prepare() {
    return Start.dsl()
        .run(http("Prepare")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(FILES_ENDPOINT)
            .upload(() -> file("classpath:///image.png"))
            .put()
            .saveTo("result", Scope.SIMULATION));
  }
```

The prepare will be called for every user requested from the user repository. Once user workflows are initialized after `prepare` execution, the information which you might require in your tests, e.g the URI of the uploaded  file, can be stored into the Simulation context, by telling the spec in `saveTo("result", Scope.SIMULATION)` explicitly. 

In Load DSL you can access the Simulation session over user sessions: 

```java
  @Dsl(name = "Shop Benchmarks")
  public LoadDsl singleTestDsl() {
    return Start.dsl()
        .run(http("Files Request")
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .header(session -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .auth()
            .endpoint(session -> session.getSimulationSession().<HttpResponse> get("result")
                .map(r -> r.getResponse().getUri())
                .map(Uri::toString)
                .orElseThrow())
            .get()
            .saveTo("result"));
  }
```

The endpoint will take the value from the simulation session. 

> **_WARNING_** While calling `saveTo()` if there is no scope is defined the default one is the user scope. 

#### Session Management in Load DSL

If the Load DSL does encompass multiple runners, you can use session objects to exchange information between specs. To store information use `session(key, object supplier)` runner. Take a look at the following example:

```java
  @Dsl(name = "Upload and Get")
  public LoadDsl loadTestPutAndGetFile() {
    return Start.dsl()
        .session("userB", () -> userProvider.take()) ❶
        .run(http("PUT text.txt")  ❷ 
            .header(session -> from(X_REQUEST_ID, "Rhino-" + userProvider.take())) ❸
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(session -> FILES_ENDPOINT)
            .upload(() -> file("classpath:///test.txt"))
            .put()
            .saveTo("result"))
        .run(http("GET text.txt")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth(session("userB")) ❹
            .endpoint(session("PUT text.txt", "endpoint")) ❺
            .get()
            .saveTo("result"));
  }
```

With line ❶ we are storing a new user instance provided by userProvider in the current user session with the key "userB". In the second HTTP spec in line ❹, we can then use the **userB** in auth() which makes the framework use the second user in HTTP request. `header()` methods in HttpSpec take functions as parameter which takes session instances ❸, so you can access user session to pick up information. 






## Load DSL

> **_NOTE_**: The reactive runner and the Load DSL is still in Beta. 

In addition to blocking approach in which runner threads will be created in simulation's Threadpool and runs the scenarios for a single user,  Rhino does offer reactive-mode in which scenarios become specifications, that describe how a load test is to be executed in a declarative way rather, and not what to run. The specification can be created by using Rhino Load DSL which will be materialized by the framework. 

To enable reactive pipeline, you need to select [ReactiveHttpSimulationRunner](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/runners/ReactiveHttpSimulationRunner.html) runner in the simulation:

```java
@Simulation(name = "Reactive Test", durationInMins = 5)
@Runner(clazz = ReactiveHttpSimulationRunner.class)
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class ReactiveBasicHttpGetSimulation {

  @Dsl(name = "Discovery")
  public LoadDsl singleTestDsl() {
    return Start.dsl()
        .run(http("Discovery")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(DISCOVERY_ENDPOINT)
            .get()
            .saveTo("result"))
        .run(some("Output").as(userSession -> {
          userSession.<Response>get("result").ifPresent(r -> System.out.println(r.getStatusCode()));
          return "OK";
        }));
  }

  @Prepare
  public static void prepare() {
    System.out.println("Preparation in progress.");
  }

  @CleanUp
  public static void cleanUp() {
    System.out.println("Clean-up in progress.");
  }
}

```

If [ReactiveHttpSimulationRunner](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/runners/ReactiveHttpSimulationRunner.html) is not selected explicitly by adding the Runner annotation, then the [DefaultSimulationRunner](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/runners/DefaultSimulationRunner.html) will be used in simulations which looks for scenario methods.  

### Writing your first DSL

Each DSL begins with `Start.dsl()` followed by runners. Runners are methods to run the spec instances defined in them. Runners can be chained together, they will then run by the same thread sequentially.

```
Start.dsl()
    .run(<some-spec>)
    .runIf(<some-spec>)
    .forEach(<some-spec>)...
```

Rhino provides two main specs to test web services, HttpSpec and SomeSpec. Furthermore, you can extend the Rhino spec framework by adding new specs which fit to your testing use cases. Let's first have a look at Specs which come out of box:

### Specs

Specs are instances describing the operation to be run by spec runners e.g [HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) specifies how a specific HTTP request would look like:

```java
return Start.dsl()
    .run(http("Files Request")
          .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
          .header(X_API_KEY, SimulationConfig.getApiKey())
          .auth()
          .endpoint(FILES_ENDPOINT)
          .get()
          .saveTo("result"))
```

### HttpSpec

[HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) describes how Http request looks like which will be run by runners. The spec begins with `http(< measurement point >)` and followed by chained builder methods. Measurement point is the identifier and used in reporting. It is the measurement name under which the measurement is recorded.   

```java
http("Files Request")
    .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
    .header(X_API_KEY, SimulationConfig.getApiKey())
    .auth()
    .endpoint(FILES_ENDPOINT)
    .get()
    .saveTo("result")
```

The **header()** method sets the request headers of the spec. There are two forms of header()-methods. The first one takes two parameters, the name of the header and the value of it. It is handy if you work with values. However, sometimes you need to access user session to read some object out of the context, so the second form which takes a lambda with user session might be helpful in this case. Another reason why you might choose to use the lambda-form is whenever you need to access a provider instance:

```java
http("Upload")
    .header(c -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
    .header(X_API_KEY, SimulationConfig.getApiKey())
    .auth()
    .upload(() -> file("classpath:///test.txt"))
    .endpoint((c) -> FILES_ENDPOINT)
    .put()
    .saveTo("result")
```

Since the DSL-methods will be called only once at the beginning, if you need to use some objects from the providers and every time a new instance of that instance, you must use a lambda form in **header()** and **endpoint()** methods. 

**auth()** call enables authorization headers to be sent in the Http request which requires a repository of authorised users e.g `@UserRepository(factory = OAuthUserRepositoryFactory.class)` on the simulation, so the authorised users can be employed in the simulation. **saveTo("result")** call stores the response object in the context with the key "result" for the next specs in the chain.

### Runners  

The runners accept [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) instances like [HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) describing an HTTP request. Let's first have a look at runner methods:

#### run(Spec)

Most times, you will work with this runner. The `run()` method basically runs a spec. It accepts `Spec` instances as parameter: 

```java
run(http("Discovery")
    .header(c -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
    .header(X_API_KEY, SimulationConfig.getApiKey())
    .auth()
    .endpoint(DISCOVERY_ENDPOINT)
    .get()
    .saveTo("result"))
```

The runner above executes [HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) discovery. 

#### runIf(Predicate<UserSession> predicate, Spec spec)

The `runIf` is a conditional runner. You might want to execute some specs if a conditional holds, e.g:

```java
return Start.dsl()
    .run(http("Upload text.txt")
        .header(c -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
        .header(X_API_KEY, SimulationConfig.getApiKey())
        .auth()
        .endpoint((c) -> UPLOAD_TARGET)
        .upload(() -> file("classpath:///test.txt"))
        .put()
        .saveTo("result"))
    .runIf((session) -> session.<Response>get("result").map(r -> r.getStatusCode() == 200).orElse(false),
        http("Read File")
        .header(c -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
        .header(X_API_KEY, SimulationConfig.getApiKey())
        .auth()
        .endpoint((c) -> UPLOAD_TARGET)
        .get());
```

In the DSL above, the second run will be executed, if the first run returns an HTTP 200. The predicate expects a parameter of UserSession. More about sessions, please refer to [Sessions](https://github.com/ryos-io/Rhino/wiki/Sessions).

#### wait(Duration)

Wait runner holds the pipeline for the duration given:
```java
Start.dsl()
    .wait(Duration.ofSeconds(1))
```


#### map(MapperBuilder<R, T> mapper)

Map runner together with map builder is used to transform one runner's result into another object.

```java
Start.dsl()
    .run(http("Files Request")
    .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
    .header(X_API_KEY, SimulationConfig.getApiKey())
    .auth()
    .endpoint(FILES_ENDPOINT)
    .get()
    .saveTo("result"))
 .map(MapperBuilder.<Response, Integer>
     from("result").doMap(response -> response.getStatusCode()))

```

In the example, we are mapping the HttpResponse type into Integer by calling getStatusCode()- method on it. 

#### forEach(ForEachBuilder<E, R> forEachBuilder)

forEach runner is used to iterate over `Iterable<T>` instances stored in the user session:

```java
  @Dsl(name = "Load DSL Request")
  public LoadDsl singleTestDsl() {
    return Start.dsl()
        .run(http("Files Request")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(FILES_ENDPOINT)
            .get()
            .saveTo("result"))
        .map(MapperBuilder.<Response, List<Integer>> from("result")
            .doMap(response -> getURIs(response)))
        .forEach(in("result").apply(uri -> some("measurement")
            .as((session) -> {
              System.out.println(uri);
              return "OK";
            }))
            .saveTo("result"));
  }
```

The first run of [HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) returns a list of URIs which are extracted by the method `getURIs(response)` and passed as list of URIs to the forEach runner. forEach runner looks Iterable instances up in the context with the key `in(<key>)` and applies subsequently the spec passed as parameter. 

#### runUntil(Predicate<UserSession>, Spec)

runUntil-runner runs a [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) instance  until the prediction holds:
```java
  @Dsl(name = "Upload File")
  public LoadDsl singleTestDsl() {
    return Start
        .dsl()
        .runUntil(ifStatusCode(200),
            http("PUT Request")
                .header(c -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
                .header(X_API_KEY, SimulationConfig.getApiKey())
                .auth()
                .upload(() -> file("classpath:///test.txt"))
                .endpoint((c) -> FILES_ENDPOINT)
                .put()
                .saveTo("result"))
        .run(http("GET on Files")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(FILES_ENDPOINT)
            .get()
            .saveTo("result2"));
  }

  private Predicate<UserSession> ifStatusCode(int statusCode) {
    return s -> s.<Response>get("result").map(Response::getStatusCode).orElse(-1) == statusCode;
  }
```

#### runAsLongAs(Predicate<UserSession>, Spec)

runAsLongAs-runner runs a [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) instance  as long as the prediction holds:
```java
    @Dsl(name = "Upload File")
    public LoadDsl singleTestDsl() {
        return Start
            .dsl()
            .runAsLongAs(ifStatusCode(200),
                        http("PUT Request")
                        .header(c -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
                        .header(X_API_KEY, SimulationConfig.getApiKey())
                        .auth()
                        .upload(() -> file("classpath:///test.txt"))
                        .endpoint((c) -> FILES_ENDPOINT)
                        .put()
                        .saveTo("result"));
    }

  private Predicate<UserSession> ifStatusCode(int statusCode) {
    return s -> s.<Response>get("result").map(Response::getStatusCode).orElse(-1) == statusCode;
  }
```

#### repeat(Spec)

The runner repeats the execution of [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) infinitely:
```java
  @Dsl(name = "Upload File")
  public LoadDsl singleTestDsl() {
    return Start
        .dsl()
        .repeat(http("GET on Files")
            .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(FILES_ENDPOINT)
            .get()
            .saveTo("result"));
  }
```

#### ensure(Predicate<UserSession>, String reason)

The runner ensures the output of preceding runner by predicate. If the ensure does not succeed, the simulation will be terminated immediately:

```java
  @Dsl(name = "Upload File")
  public LoadDsl singleTestDsl() {
    return Start
        .dsl()
        .run(http("GET on Files")
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(FILES_ENDPOINT)
            .get()
            .saveTo("result2"))
        .ensure((s) -> s.get("result").isPresent(), "No result object in session!");
  }
```





## Providers

Providers are used in load testing simulations to feed information into test entities at injection points. There are standard providers provided by the framework, like [UUIDProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/UUIDProvider.html) and [OAuthUserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/OAuthUserProvider.html), which can be used to feed user information into the tests.

The provider instances are injected to class fields annotated with [@Provider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Provider.html) annotation except the user provider which has its own annotation, [@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html):

```java
@Simulation(name = "Server-Status Simulation")
public class PerformanceTestingExample {

  @UserProvider
  private OAuthUserProvider userProvider;

  @Provider(factory = UUIDProvider.class)
  private UUIDProvider uuidProvider;
}
```

In addition to standard providers, the developers may wish to add their custom providers. In this case, the `@Provider` annotation expects a provider class:

```java
@Simulation(name = "Reactive Sleep Test")
public class ReactiveSleepTestSimulation {

  @Provider(factory = UUIDProvider.class)
  private UUIDProvider provider;

}
```

and the provider itself:

```java
public class UUIDProvider implements Provider<String> {

  @Override
  public String take() {
    return UUID.randomUUID().toString();
  }
}


```

In the `com.adobe.rhino.sdk.providers` package, you will find some useful feeder implementations e.g UUIDProvider, that you can use in your projects. 

### User Provider

[@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) is used to provide a secondary user to the simulation to realise testing scenarios require more than one user. The primary user, that is injected into scenario methods, is the one that flows through the load generator's pipeline. You can inject a second user through [OAuthUserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/OAuthUserProvider.html):

```java
@Simulation(name = "Server-Status Simulation")
public class PerformanceTestingExample {

  @UserProvider(region="US")
  private OAuthUserProvider userProvider;

}
```

[@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) takes a region attribute to select those users that are in the region the attribute specifies.







## Configuration

The Rhino projects require `rhino.properties` test configuration file which contain configuration properties and must be located in load testing project's classpath or in the file system. The configuration file's path will be passed to the factory method while creating a new Simulation instance:

```java
  public static void main(String... args) {
    Simulation.create("classpath:///rhino.properties", SIM_NAME).start();
  }
```

An example simulation configuration might look as follows:


```properties
packageToScan=io.ryos.rhino.sdk

# User Authentication
dev.auth.endpoint=https://auth-endpoint/token
dev.auth.clientId=YourClientId
dev.auth.clientSecret=123-abc
dev.auth.apiKey=YourAPIKey
dev.auth.grantType=password
dev.auth.userSource=classpath:///test_users.csv

# Service Authentication
dev.oauth.service.authentication=true
dev.oauth.service.clientId=TestService
dev.oauth.service.clientSecret=123-secret
dev.oauth.service.grantType=authorization_code
dev.oauth.service.clientCode=eyJ4NXUiO12345=
dev.oauth.bearer=service
dev.oauth.headerName=X-User-Token

# Influx DB Integration
db.influx.url=http://localhost:8086
db.influx.dbName=rhino
db.influx.username=
db.influx.password=

# Grafana Integration
grafana.endpoint=http://localhost:3000
grafana.token="<token with write access obtained from Grafana."

```

### Managing Environments

Rhino simulations are environment-aware so you can start your simulations targeting a certain environment by passing the application parameter with **-Dprofile=DEV**. Environment-aware configurations are prefixed with `<env>.<configuration>=<configuration value>`:

```properties
dev.oauth.service.authentication=true
dev.oauth.service.clientId=TestService
dev.oauth.service.clientSecret=123-secret
```

Supported environment profiles, in uppercase, **DEV**, **STAGE**, **PROD** whereas the prefix in properties file are all lowercase.

### Cross-region Tests

Rhino supports multi-user test scenarios by creating secondary users through **OAuthUserProvider**. To write cross-region tests in your simulations, you need to inject a secondary user into Simulation by using [@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) annotation which must be in another region than the primary user provided by the simulation: 

```java
@Simulation(name = "Cross region test", userRegion = "US")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class UploadLoadSimulation {

  @UserProvider(region = "EU")
  private OAuthUserProvider userProvider;

  @Scenario(name = "Cross Region Scenario")
  public void crossRegionTest(UserSession session) {
      User userUS = session.getUser(); // Primary user provided by current session.
      User userEU = userProvider.take(); // Secondary user
      // your test with both users.
  }
}

```

The user provider will then provides with a new EU user every time the take() method is called. 

Please note that as of 1.6.* the cross-region tests are only supported in scenario mode. 

### Ramp-up and Throttling

The number of requests the framework is to make, can be limited with `@Throttle` annotation on simulation entity classes. 
The `@RampUp` annotation is used to control the request volume while load testing starts. 

Ramp up requires three attributes, `startRps` that is the request-per-second at start, and a `targetRps` and the duration, in which the ramp up is applied:

```java
@Simulation(name = "Reactive Test", durationInMins = 5)
@Runner(clazz = ReactiveHttpSimulationRunner.class)
@UserRepository(factory = OAuthUserRepositoryFactory.class)
@RampUp(startRps = 10, targetRps = 2000, duration = 1)
public class RhinoEntity {
}
```

and the throttling is similar to ramp-up setup: 

```java
@Simulation(name = "Reactive Test", durationInMins = 5)
@Runner(clazz = ReactiveHttpSimulationRunner.class)
@UserRepository(factory = OAuthUserRepositoryFactory.class)
@Throttle(numberOfRequests = 1000, durationInMins = 1)
public class RhinoEntity {
}
```

at this time, the number of request, that the framework is to make, is limited by numberOfRequests value till the durationInMins expires.



### Table of Configurations

Please keep in mind that some properties like "auth.*" are bound to environments. So, they must be prefixed by environment labels: **dev**, **stage** or **prod** are valid values (as of 1.8.0).

|  Property | Description |
|---|---|
| **packageToScan** | Package name where annotated simulation entities are to be located. Wildcards not supported. The simulation scan is not recursive.  |


#### OAuth Configuration

|  Property | Description |
|---|---|
| **{env}.users.source** | file or vault. Vault support is in Beta. |
| **{env}.auth.endpoint**  | Authorization server endpoint. |
| **{env}.auth.clientId** |  Client id for user login. |
| **{env}.auth.clientSecret** | Client secret for user login.  |
| **{env}.auth.apiKey** |  Api key if the service behind the Gateway.  |
| **{env}.auth.grantType** | Grant type. |
| **{env}.auth.userSource** |  Path to user source. Core SDK currently supports only classpath CSV files e.g classpath:///test_users.csv  |

For service-to-service authentication please refer to [S2S Authentication](https://github.com/ryos-io/Rhino/wiki/Service-to-Service-Authentication) section.

|  Property | Description |
|---|---|
| **{env}.oauth.service.authentication** | **true** or **false** to enable service token authentication. |
| **{env}.oauth.service.clientId** | Client id. |
| **{env}.oauth.service.clientSecret** | Client secret to log in the client against authorization server. |
| **{env}.oauth.service.grantType** | grant type, "authorization_code" is the only supported grant type as of 1.7.1 |
| **{env}.oauth.service.clientCode** | Client code to log in the client against authorization server. |
| **{env}.oauth.bearer** | Bearer token type, "user" for user token or "service" for service token. |
| **{env}.oauth.headerName** | The name of the custom header e.g X-User-Token if bearer is used for service token. |

#### Influx DB Configuration

|  Property | Description |
|---|---|
| **db.influx.url** |  Influx DB endpoint. |
| **db.influx.dbName** | Database name. |
| **db.influx.username** | Influx DB username. |
| **db.influx.password** |  Influx DB Password. |
| **db.influx.batch.actions** | The number of metrics sent in batches.  |
| **db.influx.batch.duration** | Wait time till the batch will be sent regardless of the size of it. |
| **db.influx.policy** |  [Retention policy](https://docs.influxdata.com/influxdb/v1.7/concepts/glossary/#retention-policy-rp) found in Influx DB. |

#### Grafana Configuration

|  Property | Description |
|---|---|
| **grafana.endpoint** | Grafana endpoint, e.g http://localhost:3000 . |
| **grafana.token** | Grafana access token. |

#### Parallelism in Scenario-mode 

|  Property | Description |
|---|---|
| **runner.parallelisim** | Number of threads in non-reactive mode that a client is allowed to spawn. |

#### Http Client Configurations (from 1.6.0) 

|  Property | Description |
|---|---|
| **http.maxConnections** | Number of connections the HTTP client can handle in reactive mode. |
| **http.connectTimeout** | Return the maximum time in millisecond an the Http client can wait when connecting to a remote host. |
| **http.readTimeout** | The maximum time in millisecond an Http client can stay idle. |
| **http.handshakeTimeout** | Return the maximum time in millisecond an Http client waits until the client-service handshake is completed. |
| **http.requestTimeout** | Return the maximum time in millisecond an Http client waits until the response is completed. |

### Accessing Configurations in Simulations

The configurations can be access through [SimulationConfig](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/SimulationConfig.html) instance in Simulation instances which provides static getter methods. 





## Authentication and Authorization

Each Rhino Simulation is run by a single user (primary user) which is the consumer of the API, so every simulation needs user sources to run. A user source provides with a list of users with some attributes like login credentials, in case of that they need to log in before they are able to make a request, region, etc. Depending on the type of the user source, users might be stored in a Database, Vault, or flat file which is distributed with the Docker container along with the load testing executable.



<p align="center">
<img src="images/uml_users.jpg" width="480"/>
</p>



Users are provided by user sources and managed by user repositories. User repositories controls the life cycle of users i.e they decide when a user is to be returned upon a request from Simulations. Every Simulation instance requires a user repository regardless of test scenarios that might not need any user to generate load. If you omit the user repository, the framework creates a default repository instance to generate pseudo users which make the load generation pipeline work.

The test users might be subject to authorization to perform operations provided by the web service, therefore the framework does provide developers with `OAuthUserRepository` implementation to log in users against an authorization server. In this case, user's access token is to be sent as `Bearer` token in Authorization header in load tests scenarios. To enable authorised users for your simulation, simulation entities must have `@UserRepostory` annotation and declare the `OAuthUserRepositoryFactory.class` factory for repository implementation:

```java
@UserRepository(factory = OAuthUserRepositoryFactory.class)
```

You can run load and performance tests without users though. In this case, you just need to omit 
`@UserRepostory` annotation. Testing without users is handy if you want to generate loads for API endpoints like healthcheck which does not require any authentication.  

### Enable Users in Simulations

If you are testing web services, the workflows implemented in the service are triggered by users or other client services, that are authorised to do so. In an enterprise services landscape, OAuth is a broadly used framework to authorise users and clients which want to perform some actions on server resources. Rhino load testing framework is capable to manage load testing users, and make them logged in against an authorization server under the hood. OAuth users are stored managed in user repository from which the framework queries so many users as configured in `@Simulation` annotation:

```java
@Simulation(name = "Sample-Simulation", maxNumberOfUsers=10)
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class PerformanceTestingExample {

}
```

[@Simulation](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Simulation.html) annotation accepts **maxNumberOfUsers** attribute which defines how many users the simulation requires and **userRegion** that is the region of the primary user injected to the scenario-methods (or carried in the user session throughout the load generation loop). 

UserRepository annotation defines a factory attribute, that you can provide with a factory for user 
repositories. If the annotation is omitted, then the default factory implementation which creates a new instance of DefaultUserRepositoryImpl, generates pseudo users to get test run:

```java
@Simulation(name = "Sample-Simulation")
public class PerformanceTestingExample {
}
```

### User Sources

A user source is an instance e.g database, flat file, etc. where users can be loaded into user repositories where their life cycle will be managed. The type of user source and the location of it are configured in the properties file depending on the environment (dev, stage, prod):

```properties
stage.users.source=file
stage.auth.userSource=classpath:///test_users.csv

stage.users.source=file
prod.auth.userSource=files:///usr/local/myrhino/test_users.csv
```

**stage.users.source=file** indicates that the user source type is file based so the users can be located in the file set by **stage.auth.userSource**. 



### CSV files as User Source

CSV user source does contain a list of users with username, password, scope and region:

```
user;password;scope;region
```

| Variable  | Description  |
|---|---|
|  user | Username  |
|  pass |  Password |
|  scope | OAuth scope of the user.  |
|  region | Region id e.g US, EU, etc.  |

an example of user's csv file might look like as follows:
```
testuser_us1@ryos.io;password123;openid;US
testuser_us2@ryos.io;password123;openid;US
testuser_us3@ryos.io;password123;openid;US
testuser_us4@ryos.io;password123;openid;US
testuser_us5@ryos.io;password123;openid;US
testuser_us6@ryos.io;password123;openid;US
testuser_eu1@ryos.io;password123;openid;EU
testuser_eu2@ryos.io;password123;openid;EU
testuser_eu3@ryos.io;password123;openid;EU
```



### Accessing Users in Tests

A user session is a context object shared by scenario instances within a simulation. The framework will then pass context between scenarios as sessions objects, so the scenario has access to the objects put into the context by a former scenario:

```java
@Simulation(name = "Server-Status Simulation")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class BlockingJerseyClientLoadTestSimulation {

  @UserProvider(region = "EU")
  private OAuthUserProvider userProviderEU;

  @Provider(factory = UUIDProvider.class)
  private String uuid;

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
}

```

In addition to the users provided by the framework as method arguments in scenario methods and carried in user sessions, in multi-user tests scenarios you might want to have additional users. In this case, use can use the @UserProvider annotation and user provider injection: 

```java
  @UserProvider(region = "EU")
  private OAuthUserProvider userProviderEU;
```

The user provider accepts a region filter by its attribute in annotation. It provides then only the users from that region. Please note that, if there is no user exists from the region in user source, the provider's take() method will then return null.

> **_WARNING:_** Do not use a header line in your CSV file


The file should contain the number of users required by the load test, that is set in `@UserFeeder` annotation in your simulations. 

The default user provider searches for CSV file in your project's classpath. You still need to configure the path in rhino.properties:

```properties
{env}.auth.userSource=classpath:///test_users.csv
```



### Service-to-Service Authentication and Authorization

This section is pertaining to the **Load DSL mode**, and demonstrates how to use service to service authentication for OAuth enabled services. In **Scenario mode** you send authorization headers by using your HTTP client and its header methods.  Please refer to the HTTP client's documentation of your choice. 


```java
  @Scenario(name = "Discovery API")
  public void performHealth(Measurement measurement, UserSession session) {

    User user = session.getUser();
    OAuthUser oauthUser = null;
    if (user instanceof OAuthUser) {
      oauthUser = ((OAuthUser) session.getUser());
    }

    assert oauthUser != null;

    String serviceAccessToken = null;
    if (oauthUser.getOAuthService() != null) {
      serviceAccessToken = oauthUser.getOAuthService().getAccessToken();
    }

    var response = client
        .target(TARGET)
        .request()
        .header(X_REQUEST_ID, "Rhino-" + uuid)
        .header("Authorization", "Bearer " + serviceAccessToken)
        .header("X-User-Token", oauthUser.getAccessToken())
        .get();

    measurement.measure("Discovery API Call", String.valueOf(response.getStatus()));
  }
```

##### Please Note
Since accessing service token has been so painful, Rhino provides a new provider, OAuthServiceProvider,  available from the version [1.8.0](https://github.com/ryos-io/Rhino/pull/130).

```java

  @Provider(factory = OAuthServiceProvider.class)
  private OAuthServiceProvider serviceProvider;

```



### Using S2S in Load DSL

In web services environment, it is a common practice that client services send a service token along with the user' access tokens to APIs being tested. In this case, one of the tokens is used in `Authorization` header as `Bearer` token whereas the other token is sent in a custom header to the backend, e.g `X-Service-Token`. Other option is to send the service token with Authorization header and to use a custom one for the user's access token. The test developer can set the type of the **Bearer** which is sent in Authorization header with the configuration: `dev.oauth.bearer` whereas the `dev.oauth.headerName` defines the name of the non-bearer token. The following example demonstrates the service token being as bearer, whereas the `X-User-Token` is being used for the user token:

```
dev.oauth.service.authentication=true
dev.oauth.service.clientId=TestService
dev.oauth.service.clientSecret=123-secret
dev.oauth.service.grantType=authorization_code
dev.oauth.service.clientCode=eyJ4NXUiO12345=
dev.oauth.bearer=service
dev.oauth.headerName=X-User-Token
```

The first line enables the service-to-service authentication. The service will be authenticated with clientId, clientSecret, grantType and the clientCode against authorisation server. As of 1.6.0, the only accepted grant type value is the `authorization_code`. The service token will be sent as bearer while the user token is sent in `X-User-Token`.

> **_WARNING:_** As of 1.6.0, the only accepted grant type value for service-to-service authentication is the `authorization_code`

`dev.oauth.bearer` can take either `service` or `user` pre-defined values. The `service` string literal stands for service token as the `user` is for user token. To enable service-to-service authentication together with user token, use auth() directive on DSL:

```java
Start.dsl()
     .run(http("API Request")
        .header(session -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
        .header(X_API_KEY, SimulationConfig.getApiKey())
        .auth()
        .endpoint(FILES_ENDPOINT)
        .get()
        .saveTo("result"))
```

Please note that, the service tokens cannot be sent unattended. They must be accompanied by user tokens in requests. How to deal with test users in simulations, you can refer to [Test Users](https://github.com/ryos-io/Rhino/wiki/Testing-with-Users).

### Customizing Authentication Framework

TBD





## Measurements

While simulations are running, test metrics can be collected by using [Measurement](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/reporting/Measurement.html) instances, that are passed as method parameter to the scenario methods. The metrics collected include execution time of scenarios and the name of the measurement point, it is used in reporting and monitoring and the status of the execution which is an arbitrary *java.util.String* representation. This way you can define your own success or fail description. Measurement instance will then store the time elapsed. Each load generator scenario gets a Measurement instance passed as an argument, so the metrics can be collected in the Measurement instances. The following example scenario measures the service response along with the step name:

```java
  @Scenario(name = "Health")
  public void performHealth(Measurement measurement) {
    var response = client
            .target(TARGET)
            .request()
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .get();

    measurement.measure("Health API Call", response.getStatus());
  } 
```

After the test run, the metrics collected will be used for reports and monitoring. 



As simulations might have multiple scenarios, a scenario might consist of multiple steps that are 
run sequentially. After every load generative action/or step you may choose to record the metrics for that action. The values of the scenarios will be broken down in multiple charts on dashboards: 

```java
  @Scenario(name = "Health")
  public void performHealth(Measurement measurement) {
    var response = client
            .target(TARGET_HEALTH)
            .request()
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .get();

    measurement.measure("Health API Call", response.getStatus());

    var response = client
            .target(TARGET_VERSION)
            .request()
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .get();

    measurement.measure("Version API Call", response.getStatus());
  } 
```





## Reporting 

If you don't run the load tests in an distributed environment, starting Grafana and Influx DB docker containers on local machine might be cumbersome. In this case, it might be handy to generate simulation reports for local load testing purposes. The Rhino framework provides simulation logging feature to write simulation metrics into a flat file on the disk. To enable simulation logging you will use [@Logging](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Logging.html) on the Simulation entity. So as to enable simulation logging, you need to add `@Logging` annotation to the class:

````java
@Simulation(name = "Server-Status Simulation")
@Logging(file = "/var/log/simulation.log", formatter = GatlingLogFormatter.class)
public class PerformanceTestingExample {
  
}
````

Formatter attribute specify the format of the log file you want to use. The framework supports Gatling simulation file format withGatlingLogFormatter, so that the Gatling simulation reports can be generated by using Gatling tooling. You can omit the formatter parameter to employ the default formatting.  In addition, you can write your own formatter by implementing the `LogFormatter` interface and develop your own tooling to create simulation reports.

Moreover, during the load testing run, Rhino will also report the report into the stdout to show his heartbeat: 

```
    .-.__O\
     `Y     `-.
      )   ,
  |`-\`  (@   )    Rhino 1.1.2.RELEASE Load and Performance Testing
   \_.   `  /`     http://ryos.io
   (   >_ .` `\
    \__//‘     `

-
Starting load test for 5 minutes ...
Preparation in progress.
Number of users logged in : 2
Tests started : 20:45:35
Elapsed : 1 secs ETA : 20:50:35 (duration 5 mins)
==========================================================================
-- Number of executions --------------------------------------------------
> Discovery        Discovery                             200 2
-- Response Time ---------------------------------------------------------
> Discovery        Discovery                             200 12 ms

==========================================================================
                             Average Response Time        12 ms
                                     Total Request         2 
==========================================================================
```

Please beware of that simulation log file rotation is still an issue: https://github.com/ryos-io/Rhino/issues/11. So the log file will not be rotated unless you do employ another tool like logrotate.

 



## Rhino Extensions

### Grafana


> **_NOTE:_** Grafana Integration is available from 1.5.0

Before you configure the framework to integrate with Grafana, the Influx DB cluster must be configured as data source in Grafana, so that Grafana is able to visualise metrics from the Influx DB. On Grafana, follow the path `Configuration -> Data Source` the set up Influx DB as Data Source.

Rhino can be configured to set up your Grafana dashboards before the tests are executed to visualise the metrics stored in Influx DB. It uses the simulation's execution id that is to be unique for every execution with which the framework also create an Influx DB measurement, otherwise the metrics will be written into an existing measurement table. The simulation id can be set as environment variable - in a distributed environment, the environment variable is to be injected by container orchestration platform like Mesos, K8, etc. : 

```
export SIM_ID="123-abc"
```

To let the framework create dashboard, you need to add following configurations into rhino.properties:

```
grafana.endpoint=http://localhost:3000
grafana.token="<token with write access obtained from Grafana under Configuration -> API Keys >"
```

To enable Grafana integration for your simulation, `@Grafana` annotation is to be added to your simulation entity:

```java
@Simulation(name = "Reactive Test", durationInMins = 5)
@Grafana
public class RhinoEntity {
}
```

Once the test is started, the dashboard with the id, `$SIM_ID` will get created by the framework, if it does not exist, otherwise the dashboard will be re-used:

<p align="center">
  <img src="images/screen_grafana.png"  width="712"/>
</p>
