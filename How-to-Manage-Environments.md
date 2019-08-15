Rhino is environment aware so you can start your simulation and the simulation application with a certain environment by passing the application parameter with `-Dprofile=DEV`. Environment-aware configurations are prefixed with `<env>.<configuration>=<configuration value>`:

```properties
dev.oauth.service.authentication=true
dev.oauth.service.clientId=TestService
dev.oauth.service.clientSecret=123-secret
```

