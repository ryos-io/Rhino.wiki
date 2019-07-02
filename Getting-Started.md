The goal of this document is provide a comprehensive guide for test developers whose goal to write load and performance testing by using Rhino-core.

### Prerequisites


Before you get started:

* Rhino Java framework libraries are compiled with JDK 11. So, the dependencies attached to your project must be compatible with JDK 11. 

* Rhino projects are built as Docker containers, so you will need Docker installed on your computer to test your tests if you want to run dockerized load tests.

### What is Rhino Performance Testing Framework

Rhino Load and Performance Testing Framework is a sub-project of the Rhino umbrella project, that 
enables developers to write load and performance tests in JUnit fashion. With annotation 
based development model the load and performance test developers can provide load testing framework with metadata required for the Rhino tests and configure load and performance tests with Rhino annotations afforded by the framework. 


### Creating your first project

You can create Rhino projects by using Rhino Archetype. The Maven Archetype project allows 
developers to create new Rhino performance testing projects from the scratch:

```bash
$ mvn archetype:generate \
  -DarchetypeGroupId=io.ryos.rhino \
  -DarchetypeArtifactId=rhino-archetype \
  -DarchetypeVersion=1.1.2.RELEASE \
  -DgroupId=com.acme \
  -DartifactId=my-foo-load-tests
```

For the groupId, you need to set Maven groupId specific to your project e.g com.yourcompany.testing and the 
artifactId is some artifact id e.g `my-test-project`. 
After entering the mvn command above, a Maven project will be created which can be imported into IDE. 

You may choose to create a Rhino project without using the Rhino archetype. In this case, add the Rhino core dependency into your Maven project:

```xml
<dependency>
  <groupId>io.ryos.rhino</groupId>
  <artifactId>rhino-core</artifactId>
  <version>1.1.2.RELEASE</version>
</dependency>
```

**Rhino-hello-world** in the project's root, might be a good starting point to get started.

### Writing your first test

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

`SimulationSpecImpl` is a configurable load testing controller instance which expects a configuration file in the classpath ( classpath:// prefix is important) and the name of the simulation to be run. Please note that, currently only classpath configuration files are supported. 

The name of the simulation must match the name, set in Simulation annotation:

```java
@Simulation(name = "Server-Status Simulation")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class RhinoEntity {

  private static final String TARGET = "http://localhost:8089/api/status";
  private static final String X_REQUEST_ID = "X-Request-Id";

  @Provider(factory = UUIDProvider.class)
  private String uuid;

  @Scenario(name = "Health")
  public void performHealth(Measurement measurement) {

    var client = ClientBuilder.newClient();
    var response = client
            .target(TARGET)
            .request()
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .get();

    measurement.measure("Health API Call", String.valueOf(response.getStatus()));
  }
}
```

Once the your simulation entity is created, you can run the simulation in the main() - method:

```
simulation.start();
```

The configuration properties file does contain test application properties like in which package 
to look up the Simulation entities and further configuration options described in [Configuration](https://github.com/bagdemir/rhino/wiki/Configuration) 
section: 

```properties
packageToScan=com.myproject.tests
testName=HelloWorld

```