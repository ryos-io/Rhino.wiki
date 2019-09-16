Rhino is environment aware so you can start your simulations and the simulation applications in a certain environment set-up by passing the application parameter with **-Dprofile=DEV**. Environment-aware configurations are prefixed with `<env>.<configuration>=<configuration value>`:

```properties
dev.oauth.service.authentication=true
dev.oauth.service.clientId=TestService
dev.oauth.service.clientSecret=123-secret
```

Supported environment profiles, in uppercase, **DEV**, **STAGE**, **PROD** whereas the prefix in properties file are all lowercase.