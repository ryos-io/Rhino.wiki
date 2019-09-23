Rhino can send simulation metrics to Influx DB by using Influx DB API. To enable Influx DB integration, you need to add [@Influx](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Influx.html) annotation to the  simulation entity:

```java
@Simulation(name = "Server-Status Simulation Without User")
@Influx
public class BlockingLoadTestWithoutUserSimulation {
}
```

To configure the Influx DB integration in properties file:
```properties
db.influx.url=http://localhost:8086
db.influx.dbName=rhino
db.influx.username=
db.influx.password=
```

The metrics will be send in batches to Influx DB. 