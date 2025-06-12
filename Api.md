# Api

The Apollo API requires Authentication on all endpoints, except for the endpoints for getting an Auth Token.

Authentication in a request means adding the following header:

```
"Authorization": "my-jwt-token"
```

The JWT Tokens can be generated from the [Login](https://github.com/Wraith29/apollo-server/wiki/Api/auth#login), [Register]([Login](https://github.com/Wraith29/apollo-server/wiki/Api/auth#register), and [Refresh](https://github.com/Wraith29/apollo-server/wiki/Api/auth#refresh) endpoints.