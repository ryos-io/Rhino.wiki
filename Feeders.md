Feeders are data providers used to feed information into test entities at injection points. There are standard feeders provided by the framework, like SessionFeeder and UserFeeder, which can be used to feed session information into the tests and users, that are used in requests against services. 

The data provided by feeders are injected to class fields annotated with `@Feeder` annotation. As mentioned above, the framework provides with standard feeders, Session Feeder and User Feeder, that can be injected with `@SessionFeeder` and `@UserFeeder`.

```java
@Simulation(name = "Server-Status Simulation")
@Logging(file = "/Users/bagdemir/sims/simulation.log", formatter = GatlingLogFormatter.class)
public class PerformanceTestingExample {

  @UserFeeder(max = 1, delay = 1000, factory = IMSUserRepositoryFactoryImpl.class)
  private OAuthUser user;

  @SessionFeeder
  private UserSession userSession;

  @Feeder(factory = UUIDFeeder.class)
  private String uuid;

}
```

In addition to standard feeders, the developers may wish to add custom feeders. In this case, the `@Feeder` annotation expects a factory implementing the Feeder interface:

```java
package com.adobe.rhino.sdk.feeders;

import java.util.UUID;

public class UUIDFeeder implements Feed<String> {

  @Override
  public String take() {
    return UUID.randomUUID().toString();
  }
}

```

In the `com.adobe.rhino.sdk.feeders` package, you will find some useful feeder implementations e.g UUIDFeeder, that you can use in your projects. 

### @UserFeeder: User Provider

The @UserFeeder annotation is used to inject authenticated users to your tests. 

```java
   @UserFeeder(max = 1, delay = 1000, factory = IMSUserRepositoryFactoryImpl.class)
   private OAuthUser user;
```

The Feeder expects a factory instance which creates user repositories. By default, the IMSUserRepositoryFactoryImpl instance is backed by ClasspathUserProviderImpl which looks up a CSV file, that contains the user list. 

| Parameter  | Description  |
|:--|---|
|  *max* |  Maximum number of users injected to your simulation. The user provider must contain the users, so that the simulation can be started.  |
|  *delay* |  Delay in milliseconds, between each authentication request at authorization server. Some authorization server endpoints might blacklist the clients which attempt to log in the users in batches. |
|  *factory* | User provider factory.  |

You can write your custom factory, for instance, if you manage your users in the database. 

### @SessionFeeder: Session Context

UserSession is a container object shared throughout the simulation.  If the simulation contains multiple scenarios, you can pass information among them by using session context.

```java
  @SessionFeeder
  private UserSession userSession;
```

