Tree Gateway provides some pre defined middlewares to support advanced proxy features:

## Proxy Routers

| Router | Description |
|------------ | ------------|
|[loadBalancer](./loadBalancer) | Support load balancing for the possible targets.|
|[trafficSplit](./trafficSplit) | Support traffic splitting using weights for the possible targets.|
|[query](./query) | Support route the destination, based on a query parameter in the request.|
|[header](./header) | Support route the destination, based on a header in the request.|


## Filters

| Filter | Description |
|------------ | ------------|
|[ipFilter](./ipFilter) | Support ip filtering using whitelists and blacklists that can be updated from a database.|

## Interceptors

| Interceptor | Description |
|------------ | ------------|
|[requestBodyTransformer](./requestbodytransformer) | Use [jsonata](http://jsonata.org/) expressions to transform request body.|
|[responseBodyTransformer](./responsebodytransformer) | Use [jsonata](http://jsonata.org/) expressions to transform response body.|
|[requestHeaders](./requestHeaders) | Allow to add / update or remove a request header, before send it to destination.|
|[responseHeaders](./responseHeaders) | Allow to add / update or remove a response header, before send it to client.|
|[requestXml](./requestXml) | Transform a javascript object (or a json string) in the body of the request to a XML string.|
|[responseXml](./responseXml) | Transform a XML string in the body of the request into a javascript object.|
|[requestMustache](./requestMustache) | Use the object in the request body as a parameter to be applied to a mustache template. The result is the new request body.|
|[responseMustache](./responseMustache) | Use the object in the response body as a parameter to be applied to a mustache template. The result is the new response body.|
|[webSecurity](./webSecurity) | Add some response headers to increase the API security, protecting it from common attacks. |

## Service Discovery

| Interceptor | Description |
|------------ | ------------|
|[consul](./consul) | Consult [consul](https://www.consul.io/) registry to find out the target destination for the request.|
