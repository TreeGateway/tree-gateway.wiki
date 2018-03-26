Tree Gateway provides some pre defined middlewares:

## Error Handlers

| Middleware | Description |
|------------ | ------------|
|[json](./jsonErrorHandler) | Create a json response using a [jsonata](http://jsonata.org/) expression and the error object.|
|[mustache](./mustacheErrorHandler) | Create an error response using a [mustache](https://mustache.github.io/) template and the error object.|


## Request Loggers

| Middleware | Description |
|------------ | ------------|
| redis | Save the logs into a circular list on redis. This can be consumed by a logstash redis input directly.|
