Scenarios are the methods which enclose the load testing implementation. A simulation might contain multiple scenarios which are run sequentially. The scenario methods are to be annotated with [@Scenario](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Scenario.html) annotation in simulations which takes a name attribute. The name will be used in measurements and reporting, respectively.  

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

In the example above, the scenario method will make a HTTP GET request on target with the request header defined. You can use arbitrary implementation in scenario methods. 

The scenarios will be executed by threads leased from the threadpool underlying the framework of which number can be configured in configuration file. Please refer to [Parallelization](https://github.com/ryos-io/Rhino/wiki/Parallelization) section. 