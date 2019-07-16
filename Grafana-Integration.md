
> **_NOTE:_** Grafana Integration is still in Beta

Rhino can be configured to set up your Grafana dashboards before the tests are executed to visualise the metrics stored in Influx DB. It uses the simulation's execution id that is to be unique for every execution with which the framework also create an Influx DB measurement, otherwise the metrics will be written into an existing measurement table. 

To let the framework create dashboard, you need to add following configurations into rhino.properties:

```
grafana.endpoint=http://localhost:3000
grafana.token="<token obtained from Grafana>"
```

To enable Grafana integration for your simulation, `@Grafana` annotation is to be added to your simulation entity:

```java
@Simulation(name = "Reactive Test", durationInMins = 5)
@Grafana
public class RhinoEntity {
}
```