Configure authentication for API requests.


The Authentication configuration object must be included in the [API config](./API-Configuration) and supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| strategy | [AuthenticationStrategyConfig](#authenticationstrategyconfig) | The strategy used for authentication. | true |
| group | string[] | A list of [group](./API-Configuration#group) names that should be authenticated by this authenticator. If not provided, everything will be authenticated. | false |
| disableStats | boolean | If true, disable the statistical data recording for authentication events. | false |
| statsConfig | [StatsConfig](./StatsConfig) | Configurations for the authentication stats. | false |


## AuthenticationStrategyConfig

Configure the strategy used for authentication.

It supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| jwt | [JWTAuthentication](#jwtauthentication) | Strategy for JWT tokens. | false |
| basic | [BasicAuthentication](#basicauthentication) | Strategy for HTTP Basic authentication. | false |
| local | [LocalAuthentication](#localauthentication) | Strategy that use a local authentication. | false |
| ```<custom>``` | any | Define your own custom strategy. | false |


It is possible to use one of the pre defined authentication strategis, or to define your own, using a [middleware](./Auth-Strategy).
Example (JWT):
```json
{
    "authentication": {
        "strategy": {
            "jwt": {
                "extractFrom": {
                    "authHeader": "Bearer",
                    "queryParam": "jwt"
                },
                "secretOrKey": "secret",
                "algorithms": ["HS256", "HS384"],
                "ignoreExpiration": true,
                "verify": "verifyJwtUser"
            }
        } 
    }
}

```
Example (Custom):
```json
{
    "authentication": {
        "strategy": {
            "myJwtStrategy": {
                "secret": "secret"
            }
        }
    }}
```

The custom example above will use a [middleware](./Auth-Strategy) named ```myJwtStrategy```, that must be installed, to perform the authentication. The object configurated will be passed as parameter to the middleware initialization function:

```json
{
    "secret": "secret"
}
```

Note that you can pass anything you need here.

## BasicAuthentication

## LocalAuthentication

## JWTAuthentication

