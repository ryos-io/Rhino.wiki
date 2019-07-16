Scenarios are the methods which contain the load testing implementation. A simulation might contain multiple scenarios which are run in parallel. The scenario methods are to be annotated with `@Scenario` annotation, that takes a name attribute. The name will be then used in measurements and reporting respectively.  

```java
  @Scenario(name = "Health")
  public void performHealth(Measurement measurement) {

    var response = client
            .target(TARGET)
            .request()
            .header(X_REQUEST_ID, "Rhino-" + uuid)
            .get();

    measurement.measure("Health API Call", String.valueOf(response.getStatus()));
  }
```

In this example the scenario method is supposed to make a get request on target with request header defined. You can use arbitrary code snippet in scenario methods. 

The scenarios will be executed by threads leased from the threadpool underlying the framework of which number of threads can be configured in properties file. Please refer to [Parallelization](https://github.com/ryos-io/Rhino/wiki/Parallelization) section. 