Rhino Core SDK supports colon-separated CSV files in the following format:

```
user;pass;scope
```

| Variable  | Description  |
|---|---|
|  user | Username  |
|  pass |  Password |
|  scope | OAuth scope of the user.  |

### Please note that:
* Do not use a header line in your CSV file.
* The file should contain the number of users required by the load test. The number of test users is to be set in **@UserFeeder** annotation in your simulations. 

The default user provider searches for CSV file in your project's classpath. You still need to configure the path in rhino.properties:

```properties
{env}.auth.userSource=classpath:///test_users.csv
```

