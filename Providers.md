Providers are used to feed information into test entities at injection points. There are standard providers provided by the framework, like UUIDProvider and UserProvider, which can be used to feed user information into the tests.

The data provided by providers are injected to class fields annotated with `@Provider` annotation:

```java
@Simulation(name = "Server-Status Simulation")
public class PerformanceTestingExample {

  @UserProvider
  private OAuthUserProvider userProvider;

  @Provider(factory = UUIDProvider.class)
  private UUIDProvider uuidProvider;
}
```

In addition to standard providers, the developers may wish to add custom providers. In this case, the `@Provider` annotation expects a provider factory:

```java
@Simulation(name = "Reactive Sleep Test")
@Runner(clazz = ReactiveHttpSimulationRunner.class)
@RampUp(startRps = 1, targetRps = 10)
public class ReactiveSleepTestSimulation {

  @Provider(factory = UUIDProvider.class)
  private UUIDProvider provider;

}
```

and the provider itself:

```java
public class UUIDProvider implements Provider<String> {

  @Override
  public String take() {
    return UUID.randomUUID().toString();
  }
}


```

In the `com.adobe.rhino.sdk.feeders` package, you will find some useful feeder implementations e.g UUIDFeeder, that you can use in your projects. 

