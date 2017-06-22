Tree Gateway provides some pre defined middlewares to support advanced proxy features:

# Proxy Routers

| Router | Description |
|------------ | ------------|
|[trafficSplit](./trafficSplit) | Support traffic splitting using weights for the possible targets.|


# Filters

| Filter | Description |
|------------ | ------------|
|[ipFilter](./ipFilter) | Support ip filtering using whitelists and blacklists that can be updated from a database.|

# Interceptors

| Interceptor | Description |
|------------ | ------------|
|[responseBodyTransformer](./responsebodytransformer) | Use [jsonata](http://jsonata.org/) expressions to transform response body.|
|[requestBodyTransformer](./requestbodytransformer) | Use [jsonata](http://jsonata.org/) expressions to transform request body.|
