Rhino supports multi-user test scenarios by creating secondary users through ** OAuthUserProvider**. To write cross-region tests in your simulations, you need to inject a secondary user into Simulation by using [@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) annotation which must be in another region than the primary user provided by the simulation: 

```java
@Simulation(name = "Cross region test", userRegion = "US")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class UploadLoadSimulation {

  @UserProvider(region = "EU")
  private OAuthUserProvider userProvider;

  @Scenario(name = "Cross Region Scenario")
  public void crossRegionTest(UserSession session) {
      User userUS = session.getUser(); // Primary user provided by current session.
      User userEU = userProvider.take(); // Secondary user
      // your test with both users.
  }
}

```

The user provider will then provides with a new EU user every time the take() method is called. 

Please note that as of 1.6.* the cross-region tests are only supported in scenario mode. 