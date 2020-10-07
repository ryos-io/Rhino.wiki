
The goal of this document is to provide a comprehensive guide for test developers who want to write load and performance tests in Java by using Rhino Load and Performance Testing framework and to deploy them as Docker containers to the load testing environment. 

Rhino Load and Performance Testing Framework is Rhino's one of the sub-project and an SDK which enables developers to write load and performance tests in JUnit and Wiremock style. With the annotation-based development model, load test developers are expected to provide metadata to the framework which is required to define a load simulation. A simulation is an entity holding the information about the test, that is then materialized into a runnable load testing artifact in runtime. 

<p style="text-align: center;">
<img src="https://user-images.githubusercontent.com/1160613/95378428-30d89c80-08e4-11eb-805a-f705dfc8ca88.png" style="width:70%"/>
</p>

During load testing, Rhino collect load metrics and writes them into the stdout so you can follow the progress at the same time. In addition to that, with InfluxDB and Grafana support, you can store load metrics of runnings simulation in the time series database and monitor the running load testing session on Grafana, in real-time.



### Table of Contents

***

* Create your first project.
    - [Upgrading from 1.x](First-Project#upgrading-from-1x)
    - [Creating your first project](First-Project#creating-your-first-project) 
    - [Writing your first Simulation](First-Project#writing-your-first-simulation) 
    - [Debugging your simulations](First-Project#debugging-your-simulations) 
    - [Creating a deployable artifact](First-Project#creating-a-deployable-artifact)        
* [Simulations](Simulations) - Working with annotated load testing entities.
    - [Simulation's life-cycle](Simulations#simulation-life-cycle)
    - [Preparing and Cleaning up with @Before/@After](Simulations#preparing-and-cleaning-up-with-beforeafter) 
    - [Ramp-up and Throttling](Simulations#ramp-up-and-throttling) 
* [Providers](Providers) - Object providers used at injection points in Simulations.
* [Sessions](Sessions) - Contextual objects to store objects during testing.
    - [User Sessions](Sessions#user-sessions)
    - [Simulation (global) Sessions](Sessions#simulation-sessions) 
* [Load DSL](Load-DSL-Reference) - The DSL to write your load tests.
    - [Writing your first DSL](Load-DSL-Reference#writing-your-first-dsl)
    - [Specs](Load-DSL-Reference#specs) 
        * [http()](Load-DSL-Reference#httpspec)
        * [some()](Load-DSL-Reference#somespec) 
    - [DSL Expressions](Load-DSL-Reference#dsl-expressions)
        * [run()](Load-DSL-Reference#run)
        * [runIf()](Load-DSL-Reference#runif)
        * [wait()](Load-DSL-Reference#wait)
        * [map()](Load-DSL-Reference#map)
        * [forEach()](Load-DSL-Reference#foreach)
        * [runUntil()](Load-DSL-Reference#rununtil)
        * [runAsLongAs()](Load-DSL-Reference#runaslongas)
        * [repeat()](Load-DSL-Reference#repeat)
        * [ensure()](Load-DSL-Reference#ensure)
        * [session()](Load-DSL-Reference#session)
        * [eval()](Load-DSL-Reference#eval)
        * [verify()](Load-DSL-Reference#verify)
        * [measure()](Load-DSL-Reference#measure)
* [Configuration](Configuration) - Configuration guide for your load testing project.
    - [Environments](Configuration#environments)
    - [Simulation Configuration](Configuration#simulation-configuration)
    - [OAuth 2 Configuraton](Configuration#oauth-configuration)
    - [Influx DB Configuration](Configuration#influx-db-configuration)
    - [Grafana Configuration](Configuration#grafana-configuration)
    - [HTTP Client Configuration](Configuration#http-client-configurations-from-160)
    - [Accessing configurations in Simulations](Configuration#accessing-configurations-in-simulations)
* [Test Users](Test-users-and-services) - Test users in load tests.
    - [Enable users in Simulations](Test-users-and-services#enable-users-in-simulations)
    - [User Sources](Test-users-and-services#user-sources)
    - [Working with multiple users in Simulations](Test-users-and-services#working-with-multiple-users)
    - [Test services](Test-users-and-services#services-as-test-clients)
* [Collecting Metrics](Measurements) - Collecting metrics and reporting.
    - [Defining custom measurement points](Measurements/#a_selective_measurements)
    - [Handling retries in Metrics](Measurements/#handling_retries)
* Integrations
    - [Persisting Metrics into Influx DB Integration](Integrations#storing-metrics-in-influx-db) - Push the metrics into Influx DB. 
    - [Create Grafana dashboards for results](Integrations#grafana-integration) - Show the metrics on Grafana. 
    - [Generating Gatling metrics](Integrations#creating-reports-with-gatling) - Create Gatling simulation reports.
    - [Vault Integration](Integrations/) - Store user crendentials in Vault.
