This will configure a reference to a custom middleware and supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| name | string | The name of the middleware to be used. | true |
| options | any | Any options that will be passed to middleware initialization. | false |

Example:
```json
{
    "middleware": {
        "name": "jwt",
        "options": {
            "extractFrom": {
                "authHeader": "Bearer",
                "queryParam": "jwt"
            },
            "secretOrKey": "secret",
            "algorithms": ["HS256", "HS384"],
            "ignoreExpiration": true,
            "verify": {
                "name": "verifyJwtUser"
            }
        }
    }
} 
```

or

```yml
middleware:
  name: jwt
  options:
    extractFrom:
      authHeader: Bearer
      queryParam: jwt
    secretOrKey: secret
    algorithms:
    - HS256
    - HS384
    ignoreExpiration: true
    verify:
      name: verifyJwtUser
```

Note that any middleware referenced needs to follow the insctructions defined [here](./Middlewares).