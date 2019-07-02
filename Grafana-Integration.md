
### Grafana Integration is in Beta

Rhino can be configured to set up your Grafana dashboards before the tests are executed to visualise the metrics stored in Influx DB. It uses the simulation's execution id that is to be unique for every execution with which the framework also create an Influx DB measurement, otherwise the metrics will be written into an existing measurement table. 

To let the framework create dashboard, you need to add following configurations into rhino.properties:

```
grafana.enable=true
grafana.endpoint=http://localhost:3000
grafana.token="eyJrIjoiQ3NJbkhvMzBLeW1GZE5leXlUaEtQVzZGemhreEFueGkiLCJuIjoicmhpbm8iLCJpZCI6MX0="

```