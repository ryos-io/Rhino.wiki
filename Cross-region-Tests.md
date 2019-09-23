Rhino supports multi-test scenarios by providing secondary user with ** OAuthUserProvider** injection. To write cross-region tests in your simulations, you need to inject a second user by using [@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) annotation which has to be in another region than the one provided by the simulation, that is the primary user: 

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