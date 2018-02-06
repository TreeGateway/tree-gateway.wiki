Tree Gateway provides some pre defined middlewares to handle errors:

## Error Handlers

| Router | Description |
|------------ | ------------|
|[json](./jsonErrorHandler) | Create a json response using a [jsonata](http://jsonata.org/) expression and the error object.|
|[mustache](./mustacheErrorHandler) | Create an error response using a [mustache](https://mustache.github.io/) template and the error object.|
