Configure  [request](./Request-Interceptor) and [response](./Response-Interceptor) to the request pipeline. 

It supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| request | { [index: string]: [Interceptors](./MiddlewareConfig) } | A list of request interceptor names | true |
| response | { [index: string]: [Interceptors](./MiddlewareConfig) } | A list of response interceptor names | true |


Example:
```json
{
    "interceptor": {
        "request": {
            "my-interceptor": {
                "name":"myRequestInterceptor",
                "options": {
                    "parameter1": "value1"
                }
            }
        },
        "response": {
            "my-other-interceptor": {
                "name":"myResponseInterceptor"
            }
        }
    }
}
```

or

```yml
interceptor:
    request:
        my-interceptor:
            name: myRequestInterceptor
            options:
                parameter1: value1
    response:
        my-other- interceptor:
            name: myResponseInterceptor
```
