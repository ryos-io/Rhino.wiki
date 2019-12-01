> **Work in progress** We are currently working in the second major release of Rhino. This page will get updated.

Rhino Load and Performance Testing Framework is Rhino's one of the sub-project and an SDK which enables developers to write load and performance tests in JUnit style. With annotation based development model, the load test developers can provide the framework with metadata required for running tests. The Rhino is developed under Apache 2.0.

<p align="center">
<img src="http://ryos.io/static/integration.jpg" width="640"/>
</p>

With Influx DB and Grafana Integration, you can also monitor the current load testing and watch how services under test behaves under certain load pattern.  

## Table of Contents

* [Getting Started](#)
  * [What you need before you start](#)
  * [Creating your first project](#)
  * [Your first Simulation](#)
  * [Building the Docker container](#)
* [Simulations](#)
  * [Simulation Life-cycle](#)
* [Load DSL](#)
  * [Get started with DSL](#)
  * [Runners](#)
  * [Load Specs](#)
* [Providers](#)
  * [Built-in Providers](#)
  * [Creating custom providers](#)
* [Configuration and Simulation Set-up](#)
  * [Manage environments](#)
  * [Cross-region Tests](#)
  * [Ramp-up and Throttling](#)
* [Authentication and Authorization](#)
  * [User authentication and access tokens](#)
  * [Service-to-service authentication and service tokens](#)
  * [Customizing authentication framework](#)
* [Measurements](#)
* [Reporting](#)
* [Rhino Extensions](#)
  * [Grafana](#)