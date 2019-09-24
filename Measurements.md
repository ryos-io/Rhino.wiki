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
run sequentially. After every load generative action/or step you may choose to record the metrics for that action. The values of the scenarios 
will be broken down in multiple charts on dashboards: 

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
````