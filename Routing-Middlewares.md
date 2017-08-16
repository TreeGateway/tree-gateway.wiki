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

## Service Discovery

| Interceptor | Description |
|------------ | ------------|
|[consul](./consul) | Consult [consul](https://www.consul.io/) registry to find out the target destination for the request.|
