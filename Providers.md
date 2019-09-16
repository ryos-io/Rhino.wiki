Providers are used in load testing simulations to feed information into test entities at injection points. There are standard providers provided by the framework, like [UUIDProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/UUIDProvider.html) and [OAuthUserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/OAuthUserProvider.html), which can be used to feed user information into the tests.

The provider instances are injected to class fields annotated with [@Provider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/Provider.html) annotation except the user provider which has its own annotation, [@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html):

```java
@Simulation(name = "Server-Status Simulation")
public class PerformanceTestingExample {

  @UserProvider
  private OAuthUserProvider userProvider;

  @Provider(factory = UUIDProvider.class)
  private UUIDProvider uuidProvider;
}
```

In addition to standard providers, the developers may wish to add their custom providers. In this case, the `@Provider` annotation expects a provider class:

```java
@Simulation(name = "Reactive Sleep Test")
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

In the `com.adobe.rhino.sdk.providers` package, you will find some useful feeder implementations e.g UUIDProvider, that you can use in your projects. 

### @UserProvider

[@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) is used to provide a secondary user to the simulation to realise testing scenarios require more than one user. The primary user, that is injected into scenario methods, is the one that flows through the load generator's pipeline. You can inject a second user through [OAuthUserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/providers/OAuthUserProvider.html):

```java
@Simulation(name = "Server-Status Simulation")
public class PerformanceTestingExample {

  @UserProvider(region="US")
  private OAuthUserProvider userProvider;

}
```

[@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) takes a region attribute to select those users that are in the region the attribute specifies.