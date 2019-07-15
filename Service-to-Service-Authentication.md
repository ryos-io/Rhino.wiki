In web services environment, it is a common practice that the client services send the service token along with the user tokens to APIs being tested.

```
dev.oauth.service.authentication=true
dev.oauth.service.clientId=TestService
dev.oauth.service.clientSecret=123-
dev.oauth.service.grantType=authorization_code
dev.oauth.service.clientCode=eyJ4NXUiO123345
dev.oauth.bearer=service
dev.oauth.headerName=X-User-Token
```