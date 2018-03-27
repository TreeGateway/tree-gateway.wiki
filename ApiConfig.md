To create a new API, you can: 
  - Call a ```POST http:localhost:8001/apis``` to the Rest API
  - Call sdk.apis.addApi, when using Node SDK, or
  - Call CLI command ```$ treeGatewayConfig -c ./tree-gateway.yaml apis --add ./myApi.json```

No matters which method you are using to configure the API, you will need to provide an API configuration object that has the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| id | string | The API identifier. If not provided during API creation, an uuid is used. | false |
| name | string | The API name. | true |
| version | string | The API version. More than one version can be published for the same API name. | true |
| path | string | The path where the gateway will listen for requests that should be proxied for the current API. | true |
| description | string | An optional description for API. | false |
| group | [Group](#group)[] | Configure groups of endpoints. | false |
| proxy | [Proxy](./Proxy) | Configure the proxy engine for this API. | true |
| authentication | [AuthenticationConfig](./ApiAuthenticationConfig)[] | Configure authentication for this API. | false |
| throttling | [ThrottlingConfig](./ApiThrottlingConfig)[] | Configure rate limits for this API. | false |
| cache | [CacheConfig](./ApiCacheConfig)[] | Configure cache for this API. | false |
| circuitBreaker | [CircuitBreakerConfig](./ApiCircuitBreakerConfig)[] | Configure a [circuit breaker](http://doc.akka.io/docs/akka/snapshot/common/circuitbreaker.html) for this API. | false |
| cors | [ApiCorsConfig](./ApiCorsConfig)[] | Configure [cors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) support for this API. | false |
| filter | [Filter](./Filter)[] | A List of request filters to be added, in order, to the request pipeline. | false |
| errorHandler | [MiddlewareConfig](./MiddlewareConfig)[] | An [ErrorHandler](./Error-Handler) middleware to be called to handle any error during request pipeline processing for this API. | false |

Example:
```json
{
    "name": "TestAPI",
    "version": "1.0.0",
    "path": "test/",
    "proxy": {
        "target": {
            "host": "http://httpbin.org"
        },
        "timeout": 5000
    }
}
```

or, 

```yaml
---
name: TestAPI
version: 1.0.0
path: test/
proxy:
  target:
    host: http://httpbin.org
  timeout: 5000
```

That configuration will map any request to the base path ```/test``` to be proxied to ```http://httpbin.org```.

For example, the given URLs:
  - ```http://localhost:8000/test/get``` will point to ```http://httpbin.org/test/get```
  - ```http://localhost:8000/test/get?param=1``` will point to ```http://httpbin.org/test/get?param=1```

Assuming that your gateway is running on ```http://localhost:8000```.

## Group

Groups allow you to organize your configurations. They can be referenced by other API configurations, like throttling, cache (and others) to define behaviors that only apply to a specific set of endpoints.

The Group configuration supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| id | string | The Group identifier. | true |
| member | [Member](#member)[] | A list of group members. | true |
| description | string | An optional description for the group. | false |


## Member

Configure a member of a [Group](#group).

It supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| path | string[] | A list of request paths that belong to the group. Support [glob patterns](https://www.npmjs.com/package/minimatch) | false |
| member | string[] | A list of HTTP methods that belong to the group. | false |
| protocol | string[] | A list of protocols that belong to the group. | false |

Example:
```json
{
    "name": "TestAPI",
    "version": "1.0.0",
    "path": "test/",
    "group": [
        {
            "id": "Group1",
            "description": "Endpoints Group One",
            "member": [
                {
                    "path": ["get"], 
                    "method": ["GET"]
                }, 
                {
                    "path": ["post"], 
                    "method": ["GET"]
                }
            ] 
        },
        {
            "id": "Group2",
            "description": "Endpoints Group Two",
            "member": [
                {
                    "path": ["user-agent"] 
                }, 
                {
                    "method": ["POST"]
                }
            ] 
        }
    ],
    "proxy": {
        "target": {
            "host": "http://httpbin.org",
            "allow": ["Group1"],
            "deny": ["Group2"]
        },
        "timeout": 5000
    }
}
```

or

```yaml
---
name: TestAPI
version: 1.0.0
path: test/
group:
- id: Group1
  description: Endpoints Group One
  member:
  - path:
    - get
    method:
    - GET
  - path:
    - post
    method:
    - GET
- id: Group2
  description: Endpoints Group Two
  member:
  - path:
    - user-agent
  - method:
    - POST
proxy:
  target:
    host: http://httpbin.org
    allow:
    - Group1
    deny:
    - Group2
  timeout: 5000
```

This example show how to use groups to define rules for the proxy engine allowing or denying requests that should target the configured API.