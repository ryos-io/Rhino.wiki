
> **_NOTE:_** Grafana Integration is still in Beta

Rhino can be configured to set up your Grafana dashboards before the tests are executed to visualise the metrics stored in Influx DB. It uses the simulation's execution id that is to be unique for every execution with which the framework also create an Influx DB measurement, otherwise the metrics will be written into an existing measurement table. The simulation id can be set as environment variable - in a distributed environment, the environment variable is to be injected by container orchestration platform like Mesos, K8, etc. : 

```
export SIM_ID="123-abc"
```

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

Once the test is started, the dashboard with the id, `$SIM_ID` will get created by framework:

<p align="center">
  <img src="https://github.com/bagdemir/rhino/blob/master/rhino_grafana.png"  width="640"/>
</p>