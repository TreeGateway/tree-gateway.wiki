Tree Gateway provides some pre defined middlewares:

## Error Handlers

| Middleware | Description |
|------------ | ------------|
|[json](./jsonErrorHandler) | Create a json response using a [jsonata](http://jsonata.org/) expression and the error object.|
|[mustache](./mustacheErrorHandler) | Create an error response using a [mustache](https://mustache.github.io/) template and the error object.|


## Stats Request Mappers

| Middleware | Description |
|------------ | ------------|
| path | Use the ```request.path``` as an agregator for the request statistcs.|
| operation | Use a combination fo  ```request.method``` and ```request.path``` as an agregator for the request statistcs.|
| total | Aggregates all reqeusts to the same API together.|
