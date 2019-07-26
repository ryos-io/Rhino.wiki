User sessions are shared states between scenarios. In non-reactive mode, a simulation might contain multiple scenarios in its scope. The scenario methods will then be executed sequentially by the framework while accepting the session instances as method arguments. This will give test developers the opportunity to add some object into the sessions context where the next scenarios are able to pick up from:

```java
  @Scenario(name = "Scenario 1")
  public void performScenario1(Measurement measurement, UserSession session) {
      session.add("variable", 1);
  }

  @Scenario(name = "Scenario 2")
  public void performScenario2(Measurement measurement, UserSession session) {
      session.get("variable").ifPresent(var -> out.println(var));
  }

```

Sessions contain also information about the user:

```java
  session.getUser();
```