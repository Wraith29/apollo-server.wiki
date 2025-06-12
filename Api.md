# Api

The Apollo API requires Authentication on all endpoints, except for the endpoints for getting an Auth Token.

Authentication in a request means adding the following header:

```
"Authorization": "my-jwt-token"
```

The JWT Tokens can be generated from the [login](https://github.com/Wraith29/apollo-server/wiki/Api/auth#login), [register](https://github.com/Wraith29/apollo-server/wiki/Api/auth#register), and [refresh](https://github.com/Wraith29/apollo-server/wiki/Api/auth#refresh) endpoints.