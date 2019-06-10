
### This is a Draft for 1.1.0

Rhino can be configured to set up your Grafana dashboards before the tests are executed. It uses the simulation's execution id that is to be unique for every execution with which the framework also create an Influx DB measurement, otherwise the metrics will be written into an existing measurement table. 