To create a new API, you can: 
  - Call ```POST http:localhost:8001/apis``` to the Rest API
  - Call sdk.apis.addApi, when using Node SDK, or
  - Call CLI command ```sh$ treeGatewayConfig -u <userName> -p <password> -s <swaggerURI> apis --add ./myApi.json```

No matters which method you are using to configure the API. You will need provide an API configuration object that has the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| id | string | The API identifier. If not provided during API creating, an uuid is used. | false |
| name | string | The API name. | true |
| version | string | The API version. More than one version can be published for the same API name. | true |
| path | string | The path where the gateway will listen for requests that should be proxied for the current API. | true |
| description | string | An optional description for API. | false |
| group | [Group](#group)[] | Configure groups of endpoints. | false |
| proxy | [Proxy](./Proxy) | Configuration for the API proxy engine. | true |
| throttling | [ThrottlingConfig](./ThrottlingConfig)[] | Configuration for the API proxy engine. | false |
| authentication | [AuthenticationConfig](./AuthenticationConfig) | Configuration for API authentication. | false |
| cache | [CacheConfig](./CacheConfig)[] | Configuration for API cache. | false |
| circuitBreaker | [CircuitBreakerConfig](./CircuitBreakerConfig)[] | Configuration for api [circuit breaker](http://doc.akka.io/docs/akka/snapshot/common/circuitbreaker.html). | false |
| cors | [ApiCorsConfig](./ApiCorsConfig)[] | Configure [cors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) support for API requests. | false |

## Group

