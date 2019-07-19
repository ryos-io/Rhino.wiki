User sessions are shared states between scenarios. In non-reactive mode, a simulation might contain multiple scenarios. The scenarios will then executed sequentially by the framework.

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