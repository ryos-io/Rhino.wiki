Sessions are shared states between scenarios, in non-reactive mode, or specs in reactive mode:

```java
  @Scenario(name = "Health")
  public void performHealth(Measurement measurement, UserSession session) {
    var response = client
        .target(TARGET)
        .request()
        .header(X_REQUEST_ID, "Rhino-" + uuid)
        .get();

    measurement.measure("Health API Call", String.valueOf(response.getStatus()));
  }

```