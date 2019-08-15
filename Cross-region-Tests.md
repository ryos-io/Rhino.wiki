To write cross region tests in your simulations, you need to inject a second user by using [@UserProvider](http://ryos.io/static/javadocs/io/ryos/rhino/sdk/annotations/UserProvider.html) annotation which has to be in another region than the one provided by the simulation: 

```java
@Simulation(name = "Cross region test", userRegion = "US")
@UserRepository(factory = OAuthUserRepositoryFactory.class)
public class UploadLoadSimulation {

  @UserProvider(region = "EU")
  private OAuthUserProvider userProvider;

  @Scenario(name = "Cross Region Scenario")
  public void crossRegionTest(UserSession session) {
      User userUs = session.getUser(); // Primary user provided by current session.
      User userEu = userProvider.take(); // Secondary user
      // your test with both users.
  }
}

```