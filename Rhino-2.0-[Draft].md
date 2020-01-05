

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

  * Rhino framework is compiled with JDK 11. So, the dependencies attached to your project must be compatible with JDK 11+. 
  * Rhino projects are built as Docker containers, so you will need Docker installed on your computer to be able to test your simulations.

  ### Upgrading from 1.x

  Please note that there are some major changes beginning from the version 2.0 and if you want to upgrade to the newest version of Rhino, we strongly recommend evaluating your decision before you move on. The biggest change in the new versions is that the scenario mode is not supported anymore. If your load tests rely on scenarios, methods annotated with @Scenario, then you will need to translate the tests to the Load DSL. The reason why we discarded the scenarios is, because of the concurrency management. The scenario mode was implemented in classical blocking model and threads might get blocked instead of doing their jobs, namely generating load.  

  Let's imagine a load testing scenario in which our load tests upload big files through the API. If you used scenarios prior to 2.0 and your load test framework is configured to have max. 100 threads, depending on the bandwidth and I/O performance, the threads will be busy with uploading 100 files at a certain point of time. But, in reactive mode the framework needs much less threads to achive a similar job and get the job done more efficently. Because, the reactive pipeline will take new chunks of bytes to upload as the capacity in the reactive pipeline allows so and if the pipeline reaches its limits, the consumers requesting data will signal the providers for on-hold till the capacity becomes available on the consumer side again. So, in reactive mode the number of threads will not define your limits and become the bottleneck and but the capacity of your service under test. It is what we want achive with load tests.

  If you want to stick with scenario mode, you must use the Rhino 1.x in your projects. If you plan to write new load tests with Rhino, we highly recommend using the DSL from the reasons which we tried to explain, above. 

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

      private static final String PROPS= "classpath:///rhino.properties";❶ 

      public static void main(String ... args) { 
          Simulation.create(PROPS, MySimulation.class).start(); ❷
      }
  }
  ```

  ❷ *Simulation* is the load testing controller which takes an absolute path to configuration file ❶ as parameter (in the example above, the properties file is in the classpath, therefore `classpath://<absolute path to configuration file>`) and the class type of the simulation which is to be run. Alternatively, you can put the properties file outside of the classpath e.g somewhere on your disk: "*file:///etc/init.d/rhino.properties*". The Java properties file contains application configuration, that is needed to run the load testing application. A minimal **rhino.properties** might look as follows:

  ```properties
  # Where to find simulations
  packageToScan=io.ryos.rhino.sdk.simulations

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
  $ mvn -e clean install
  ```

  After building the docker artifact, you can run the Docker artifact in CLI: 

  ```shell
  $ docker run -it your-project:latest
  ```



  ## Simulations 

  Simulations are annotated test entities which will be materialized into reactive components and run by the reactive pipeline to generate synthetic load depending on the implementation against an instance under test. So as to create a new simulation entity, create a plain Java object with [@Simulation](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Simulation.html) annotation. The simulation class does nothing unless the test developer add **DSL** instances to it. A **Simulation** entity starts with [@Simulation](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Simulation.html) annotation with a name attribute, that identifies the simulation in reporting. The name should be unique:

  ```java
  @Simulation(name = "Reactive Monitor Test")
  public class MonitorWaitSimulation {

    private static final String FILES_ENDPOINT = getEndpoint("files");
    private static final String MONITOR_ENDPOINT = getEndpoint("monitor");
    private static final String X_REQUEST_ID = "X-Request-Id";
    private static final String X_API_KEY = "X-Api-Key";

    @UserProvider(region = "US") ❶
    private OAuthUserProvider userProvider;

    @Provider(clazz = UUIDProvider.class) ❷
    private UUIDProvider uuidProvider;

    @Dsl(name = "Upload File") ❸ 
    public LoadDsl uploadAndWaitLoadTest() {
      return Start.dsl() 
          .run(http("Upload") ❹
              .header(session -> from(X_REQUEST_ID, "Rhino-" + uuidProvider.take()))
              .header(X_API_KEY, SimulationConfig.getApiKey())
              .auth()
              .upload(() -> file("classpath:///test.txt"))
              .endpoint(session -> FILES_ENDPOINT)
              .put()
              .saveTo("result"))❺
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

  ❶ Injects a UserProvider instance into the injection point. Simulation classes may contain provider injection points to inject built-in or custom providers. Providers are factory instances to create objects which are to be used in load test implementations like UUIDs ❷ created by UUIDProvider. ❸ DSL methods which are annotated with `@Dsl` annotation, will be materialised into reactive components, so you will not need to control the parallelization level since the reactive framework will take care about it for you. More about [Load DSL](https://github.com/ryos-io/Rhino/wiki/Reactive-Tests-and-Load-DSL).  ❹ DSL methods consist of chained method calls to create LoadDSL instances. The first call `Start.dsl()` returns a `Runnable`. Runnable interface provides with runner methods run load execution specs like Http request spec.  ❺ After a spec execution the result can be stored in the session context.

  ### Simulation life-cycle

  The framework streams [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) instances as tokens through the load generation loop. It creates a new [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) for each user and let them loop through the load generation cycle. Load generation cycle consists of materialized reactive components through which the [UserSession](https://github.com/ryos-io/Rhino/wiki/Sessions) flow. Once all reactive components are run in the load generation cycle, the framework starts from the beginning with a clean user session. 

  User sessions are contextual objects which can be used to store data to share between reactive components. After a load generation loop completes, the user session will be discarded and for the next cycle a new session instance will be created. 

  <p align="center">
    <img src="http://ryos.io/static/load_loop.jpg" />
  </p>

  The preparation and clean-up steps will run for each user before a simulation starts and after it completes. These steps are handy if you want to set up simulations by creating new resources and clean up the allocated resources after the simulation completes.

  Please note that, if your simulation does not require any users, the framework creates synthetic users under the hood anyway to make the load generation loop run. Users, and user session instances respectively, are used as tokens.

  #### Preparing and Cleaning up with @Before/@After

  You can take advantage of adding an initialisation step by providing a set-up method which is annotated with `@Before` annotation and it is run before every Simulation. It is handy to have a method with `@Before` to allocate resources you need in your simulation. Like `@Before` the framework does provide an `@After` annotation which is used to clean-up resources allocated during the simulation. `@After` method is run after Simulation completes. `@Before`/`@After` methods like DSL methods return a Load DSL instance:

  ```java
  @Before ❶
  public LoadDsl setUp() { ❷
    return Start.dsl()
      .run(http("Prepare by PUT text.txt") ❸
        .header(session -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
        .header(X_API_KEY, SimulationConfig.getApiKey())
        .auth()
        .endpoint(session -> FILES_ENDPOINT)
        .upload(() -> file("classpath:///test.txt"))
        .put().saveTo("Prepare by PUT text.txt", Scope.SIMULATION)) ❹
      .session("files", ReactiveMultiUserCollabSimulation::getFiles) 
      .forEach("test for each", in(session("files")) ❺
      .doRun(file -> http("PUT in Loop") 
        .header(X_API_KEY, SimulationConfig.getApiKey())
        .auth()
        .endpoint(session -> FILES_ENDPOINT + "/" + file)
        .upload(() -> file("classpath:///test.txt"))
        .put()).saveTo("uploads", Scope.SIMULATION));
  }
  ```

  Let us have a look at the example above. ❶ The preparation method starts with `@Before` annotation. You can call the method what you want. The `@Before` method must return ❷ a LoadDsl instance which is created by chained DSL calls starting with ❸. The output of HTTP specs can be stored in sessions  ❹ and they can be accessed in following HTTP calls by access the objects with their session keys ❺. 




  ### Sessions

  Sessions are contextual objects to maintain state during load test execution and to share data between DSL components. Session objects are stored with a session key with which it can be accessed. There are two kinds of session objects for two different life-cycles:

  #### User Sessions

  Rhino creates [UserSession](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/data/UserSession.html) instances as tokens which loop through the load generation pipeline and used to generate synthetic load on services. The framework creates a new UserSession for each user instance. It lets UserSession instances stream through the load generation loop to generate synthetic load. Load generation loop consists of user created DSL components which are part of reactive pipeline and the framework sends a new token as pipeline event, so the existing UserSession instance will be discarded after completion of load generation loop. 

  ```java
  @Before
  public LoadDsl setUp() {
    return Start.dsl()
        .run(http("Prepare by PUT text.txt")
            .header(session -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(session -> FILES_ENDPOINT)
            .upload(() -> file("classpath:///test.txt"))
            .put().saveTo(Scope.SIMULATION)) ❶
        .session("files", ReactiveMultiUserCollabSimulation::getFiles) ❷
        .forEach("test for each", in(session("files")).doRun(file -> http("PUT in Loop")
            .header(X_API_KEY, SimulationConfig.getApiKey())
            .auth()
            .endpoint(session -> FILES_ENDPOINT + "/" + file)
            .upload(() -> file("classpath:///test.txt"))
            .put()).saveTo("uploads", Scope.SIMULATION));
  }
  ```

  A new session instance will be created every time a testing cycle is started. After all DSL components processed the user session instance in the reactive pipeline, the session object and its state, respectively, will be discarded. For the next turn, a newly created session instance will be created and passed through the reactive components. If you want to keep a state during the whole simulation execution, [simulation session](https://github.com/ryos-io/Rhino/wiki/Sessions#simulation-sessions) is the right place to retain the data throughout the simulation. 

  User session instance contain also information about the user which can be accessed by calling getUser method:

  ```java
    userSession.getUser();
  ```

  There are two ways to store data in session context. The first one is to tell the spec to store the result object into the session ❶ by calling the saveTo()-method. The method takes a scope argument which define in which context the result object needs to be stored. If you omit the scope, the default is the user session which will be reset after the loop generation cycle. The second way to store objects in session is to use the session DSL ❷. In the example, we store a list of files under "files" key and access the files in forEach DSL under the same key.

  In the next sections, we will take a deeper look into simulation session and DSL items. 

  #### Simulation Sessions

  Simulation session is just like user sessions a contextual object to store data during the simulation's lifetime. In contrast to the user sessions, the data stored in the simulation session is available throughout the simulation execution. There are a couple of ways to access the simulation session. If you have a reference to the user session, the simulation session is accessible through user session instances:

  ```java
     userSession.getSimulationSession()
  ```

  Like user session, you can use DSL methods like saveTo() and session() to store and access objects in simulation sessions. Both methods have overloaded version which takes scope as parameter. The default scope is user session if you omit. For instance, in the previous code example, to tell your specs to store objects in the simulation session, we set the session scope to simulation session by passing the scope as parameter,  `saveTo("result", Scope.SIMULATION)` , explicitly. 

  One way you can access objects in simulation session by using the handle of user sessions: 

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

  Another way is to use builders which are provided by the framework and facilitate working with DSLs. In the following example, the forEach runner reads a list of objects from the global session context, that is simulation session and runs the spec for each item in the list:

  ```java
  forEach("test for each", in(global("files")).doRun(/* spec to run */)
  ```

  You may want to access the user session, then use session() builder method instead of global():

  ```java
  forEach("test for each", in(session("files")).doRun(/* spec to run */)
  ```

  > **_WARNING_** While calling `saveTo()` if there is no scope is defined the default one is the user session scope. 

  Simulation session becomes handy if you plan to store objects which need to be stored throughout the simulation. For instance, you may want to initialize a resources hierarchy before the simulation execution in preparation step, that is to be accessed in the load testing scenario. 




  ## Load DSL

 In contrast to blocking thread model in which threads will be created in Threadpools and run load tests, Rhino offers reactive-mode in which test methods become specifications, that describe how a load test is to be executed in a declarative way rather than implementing what to run. With reactive approach and the DSL, the test developers do not necessarily need to deal with concurrency or HTTP client configuration. The framework materializes the DSL into reactive components and takes care of thread and connection management.

Similar to Java's stream framework, the load DSLs will be defined as chained method calls. The DSL method returns a Load DSL instance:

  ```java
  @Simulation(name = "Reactive Test", durationInMins = 5)
  @UserRepository(factory = OAuthUserRepositoryFactory.class)
  public class ReactiveBasicHttpGetSimulation {

    @UserProvider
    private OAuthUserProvider userProvider;

    @Dsl(name = "Discovery")
    public LoadDsl singleTestDsl() {
      return Start.dsl() ❶
          .run( ❷
             http("Discovery") ❸
              .header(c -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
              .header(X_API_KEY, SimulationConfig.getApiKey())
              .auth()
              .endpoint(DISCOVERY_ENDPOINT)
              .get()
              .saveTo("result"));
    }
  }

  ```

The specification can be created by using Rhino Load DSL which will be materialized by the framework.  DSL methods starts with DSL builder ❶ which is followed by runners, the methods run the Specs ❷. Runners accept load testing specifications like HttpSpec ❸ which will be materialized as reactive components in the load testing pipeline.

  ### Writing your first DSL

Every DSL begins with `Start.dsl()` builder, that is followed by runner methods. Runner methods are such that used to describe how to run spec instances which are passed to them as parameters. Runners can be chained together to build more complex DSL structures:

  ```java
  Start.dsl()
      .run(/*<some-spec>*/)
      .runIf(/*<some-spec>*/)
      .forEach(/*<some-spec>*/); /* more runners */
  ```

  Rhino provides two spec types to test web services, the HttpSpec, that is used to describe the HTTP calls against services, and the SomeSpec, that allows developers to execute arbitrary code snippets, Runners. Furthermore, you can extend the Rhino spec framework by adding custom specs which fit to your testing use cases. Before we take a deeper look at Runner methods, let us first start with Specs:

  ### Specs

  Specs are instances describing the operation to be run by runners e.g [HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) specifies how a specific HTTP request would look like:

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

  #### HttpSpec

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

  #### SomeSpec

  SomeSpec can be used to run arbitrary code in runners. SomeSpec is handy if you want to test something within the reactive pipeline, but you need to pay attention to that your code is not blocking so the pipeline does not get blocked. 

  ```java
  @Dsl(name = "Random in memory file")
  public LoadDsl testRandomFiles() {
    return Start.dsl()
        .run(some("test").as(s -> {
          return "OK";
        }));
    }
  ```

  SomeSpec's `as()` DSL takes a lambda function which contains the code which is to be executed and returns a String object which describes the status of code execution, that will be used in reporting. 

  ### Runners  

Runners accept [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) instances like [HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) describing an HTTP request and materialises them into reactive components. They define how to run Spec instances which are passed to them. Runners are used in chained method calls and they are run subsequently. Simple runners take only spec instances as parameters whereas more complex ones may take spec builders, that are helpers to build runner instances. Let us take a closer look at the runners, first:

  #### run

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

 The runner above executes [HttpSpec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/HttpSpec.html) discovery and stores the result of the HTTP request in the session context with the key "result".

  #### runIf

The `runIf` is a conditional runner as the run() DSL runs the spec with a conditional. If the conditional meets, then the Spec which is passed to the runner will be executed right away, otherwise it will be omitted:

  ```java
return Start.dsl()
  .run(http("Upload text.txt")
     .header(session -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
     .header(X_API_KEY, SimulationConfig.getApiKey())
     .auth()
     .endpoint(session -> UPLOAD_TARGET)
     .upload(() -> file("classpath:///test.txt"))
     .put()
     .saveTo("result"))
  .runIf(session -> 
      session.<Response>get("result").map(r -> r.getStatusCode() == 200).orElse(false),
          http("Read File")
          .header(session -> from(X_REQUEST_ID, "Rhino-" + userProvider.take()))
          .header(X_API_KEY, SimulationConfig.getApiKey())
          .auth()
          .endpoint(session -> UPLOAD_TARGET)
          .get());
  ```

In the DSL above, the second runner will then be executed, if the first runner returns an HTTP 200. The first parameter to the runner is a predicate, a lambda which expects a parameter of UserSession (more about sessions, please refer to [Sessions](https://github.com/ryos-io/Rhino/wiki/Sessions)). The predicate above reads the status code out of session and if the result is HTTP 200 OK, then the "Read File" spec will be run. 

  #### wait

Wait runner holds the pipeline for the duration given:
  ```java
  Start.dsl().wait(Duration.ofSeconds(1))
  ```


  #### map

Map runner together with map builder is used to transform one runner's result into another object which might be used in the next runners. The builder expects a builder, first, to read the result object out of the session and then to map the result object into the new type:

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

In the example, we are mapping the HttpResponse object into Integer by calling getStatusCode()- method.

  #### forEach

forEach DSL is used to iterate over `Iterable<T>` instances, that are put in the user session by the preceding runners. Let us take a look at the following in example in which we first make an HTTP request of which response will be mapped into a list of URIs and then we output those with a SomeSpec instance:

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
     .forEach("test for each", in(session("files")).doRun(uri -> 
        some("output").as(outputSpec(uri))));
}

private Function<UserSession, String> outputSpec(Object uri) {
  return session -> {
    System.out.println(uri);
    return "OK";
  };
} 
  ```

forEach DSL takes a name parameter which is used in reporting, and a builder which is used to create the runner instance itself. The builder is created as follows:

```java
in(session("object's key")).doRun(obj -> spec());
```

Which translates into, look up an object with the key "object's key" in the session, and do run for each object the spec, passed in the lambda of doRun. The object in the sessions must be a java.lang.Iterable.

  #### runUntil

runUntil is a loop DSL which runs a [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) instance until the prediction holds:
  ```java
@Dsl(name = "Upload File")
public LoadDsl singleTestDsl() {
  return Start.dsl()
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
       .get().saveTo("result2"));
  }

  private Predicate<UserSession> ifStatusCode(int statusCode) {
    return session -> session.<Response> get("result")
      .map(Response::getStatusCode).orElse(-1) == statusCode;
  }
  ```

  #### runAsLongAs

  runAsLongAs-runner runs a [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) instance  as long as the prediction holds:
  ```java
  @Dsl(name = "Upload File")
  public LoadDsl singleTestDsl() {
    return Start.dsl()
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

The first parameter to the DSL is the predicate which needs to hold 

  #### repeat

  The runner repeats the execution of [Spec](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/dsl/specs/Spec.html) infinitely:
  ```java
  @Dsl(name = "Upload File")
  public LoadDsl singleTestDsl() {
    return Start.dsl()
       .repeat(http("GET on Files")
          .header(c -> from(X_REQUEST_ID, "Rhino-" + UUID.randomUUID().toString()))
          .header(X_API_KEY, SimulationConfig.getApiKey())
          .auth()
          .endpoint(FILES_ENDPOINT)
          .get()
          .saveTo("result"));
    }
  ```

  #### ensure

  The runner ensures the output of preceding runner by predicate. If the ensure does not succeed, the simulation will be terminated immediately:

  ```java
  @Dsl(name = "Upload File")
  public LoadDsl singleTestDsl() {
    return Start.dsl()
       .run(http("GET on Files")
          .header(X_API_KEY, SimulationConfig.getApiKey())
          .auth()
          .endpoint(FILES_ENDPOINT)
          .get()
          .saveTo("result2"))
          .ensure(s -> s.get("result").isPresent(), "No result object in session!");
    }
  ```





  ## Providers

  Providers are factory instances which are used in load testing simulations to create and feed data to the test entities at injection points. The load testing framework works like an Inversion-of-Control container to inject dependencies into the simulation instances. The built-in providers, [UUIDProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/UUIDProvider.html) and [OAuthUserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/OAuthUserProvider.html) are embedded in the framework and ready to use, still you can create your custom providers by implementing [Provider]() interface to extend the framework.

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

UserRepository annotation defines a factory attribute, that you can provide with a factory for user repositories. If the annotation is omitted, then the default factory implementation which creates a new instance of DefaultUserRepositoryImpl, generates pseudo users to get test run:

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
