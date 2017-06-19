Configurations for [cors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) requests.

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| origin | [CorsOrigin](#corsorigin) | Configures the Access-Control-Allow-Origin CORS header. | true |
| methods | string[] | Configures the Access-Control-Allow-Methods CORS header. (ex: ['GET', 'PUT', 'POST']) | false |
| allowedHeaders | string[] | Configures the Access-Control-Allow-Headers CORS header. (ex: ['Content-Type', 'Authorization']). If not specified, defaults to reflecting the headers specified in the request's Access-Control-Request-Headers header. | false |
| exposedHeaders | string[] | Configures the Access-Control-Expose-Headers CORS header. (ex: ['Content-Range', 'X-Content-Range']). If not specified, no custom headers are exposed. | false |
| credentials | boolean | Configures the Access-Control-Allow-Credentials CORS header. Set to true to pass the header, otherwise it is omitted. | false |
| maxAge | string | Configures the Access-Control-Max-Age CORS header. You can inform the amount of milisencods, or use a [human-interval](https://www.npmjs.com/package/human-interval) string to pass the header, otherwise it is omitted. | false |
| preflightContinue | boolean | Pass the CORS preflight response to the next handler. | false |


## CorsOrigin

Configures the Access-Control-Allow-Origin CORS header.

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| enableAll | boolean | If true, enable all origins to make cors requests. | false |
| disableAll | boolean | If true, disable all origins to make cors requests. | false |
| allow | [CorsOriginConfig](#corsoriginconfig)[] | Specify which origins are allowed. | false |
| middleware | [MiddlewareConfig](./MiddlewareConfig) | An installed ```'cors'``` [middleware function](./Cors-Handler), called to resolve if the request should be allowed. | false |

All of those properties are optional, but one (and only one) of them must be present in the configuration object.

Some examples:
```json
{
    "cors" : [{
        "origin": {
            "enableAll": true
        }
    }]
}
```
and 
```json
{
    "cors" : [{
        "origin": {
            "allow": { "value": "http://example1.com"}
        },
        "methods": ["GET", "PUT", "POST"],
        "allowedHeaders": ["Content-Type", "Authorization"]
    },
    {
        "origin": {
            "allow": { "value": "http://example2.com"}
        },
        "methods": ["PUT", "POST"]
    }]
}
```

or 

```yml
cors:
- origin:
    enableAll: true
```

and 

```yml
cors:
- origin:
    allow:
      value: http://example1.com
  methods:
  - GET
  - PUT
  - POST
  allowedHeaders:
  - Content-Type
  - Authorization
- origin:
    allow:
      value: http://example2.com
  methods:
  - PUT
  - POST
```


## CorsOriginConfig

Configures the allowed cors origins.

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| regexp | string | Use regular expressions to check origins that must be allowed. | false |
| value | string | The origin that must be allowed. | false |

All of those properties are optional, but one (and only one) of them must be present in the configuration object.

Example:
```json
{
    "cors" : [{
        "origin": {
            "allow": { "regexp": "/example\\.com$/"}
        }
    }]
}
```

or 

```yml
cors:
- origin:
    allow:
      regexp: "/example\\.com$/"
```

This example will reflect any request that is coming from an origin ending with "example.com".