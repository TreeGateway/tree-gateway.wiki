# Interceptors

Tree Gateway provides some pre defined interceptors:

| Interceptor | Description |
|------------ | ------------|
|[responseBodyTransformer](#responsebodytransformer) | Use [jsonata](http://jsonata.org/) expressions to transform response body.|
|[requestBodyTransformer](#requestbodytransformer) | Use [jsonata](http://jsonata.org/) expressions to transform request body.|

## responseBodyTransformer:

This interceptor needs to receive an options object containing the [jsonata](http://jsonata.org/) expression to be applied for transformation.

The following configuration maps all endpoints from ```http://httpbin.org``` and applies a transformation on the response for the operation ```GET``` on path ```/get``` (```GET http://httpbin.org/get```). 

```yml
---
name: TestInterceptedAPI
version: 1.0.0
path: "/responsetransform"
group:
- id: Group1
  description: Endpoints Group One
  member:
  - path:
    - get/
    method:
    - GET
proxy:
  target:
    host: http://httpbin.org
  timeout: five seconds
  interceptor:
    response:
      - middleware:
          name: responseBodyTransformer
          options:
            expression: >
              {
                'argumentNames': $sort($keys(args), function($l, $r) {
                    $l < $r
                  })
              }
        group:
          - Group1

```        
It will transform the original response returned by the API. For the given URL:

```
http://httpbin.org/get?arg1=1&param2=2
```

Httpbin returns:

```json
{
  "args": {
    "arg1": "1", 
    "param2": "2"
  }, 
  "headers": {
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8", 
    "Accept-Encoding": "gzip, deflate, sdch", 
    "Accept-Language": "en-US,en;q=0.8,pt;q=0.6", 
    "Connection": "close", 
    "Cookie": "_ga=GA1.2.1324135042.1476879149; _gauges_unique_year=1; _gauges_unique=1", 
    "Host": "httpbin.org", 
    "Upgrade-Insecure-Requests": "1", 
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
  }, 
  "origin": "189.13.176.105", 
  "url": "http://httpbin.org/get?arg1=1&param2=2"
}
```

And our gateway configuration transforms it to:

```json
{
    "argumentNames": [
        "param2", "arg1"
    ]
}
```
when accessing ```http://<gatewayaddress>/responsetransform?get?arg1=1&param2=2```

## requestBodyTransformer:

This interceptor needs to receive an options object containing the [jsonata](http://jsonata.org/) expression to be applied for transformation.

This interceptor requires that you set ```parseReqBody: true``` in your proxy configuration.

The following configuration maps all endpoints from ```http://httpbin.org``` and applies a transformation on the request for the operation ```POST``` on path ```/post``` (```POST http://httpbin.org/post```). 

```yml
---
name: TestInterceptedAPI
version: 1.0.0
path: "/requesttransform"
group:
- id: Group1
  description: Endpoints Group One
  member:
  - path:
    - post/
    method:
    - POST
proxy:
  target:
    host: http://httpbin.org
  parseReqBody: true
  timeout: five seconds
  interceptor:
    request:
      - middleware:
          name: requestBodyTransformer
          options:
            expression: >
              {
                'name': Account.'Account Name',
                'myPurpleProducts':Account.Order[*].Product[Description.Colour='Purple']
              }
        group:
          - Group1

```        
It will transform the original request received by the Gateway. For Example:

```json
{
  "Account": {
    "Account Name": "Firefly",
    "Order": [
      {
        "OrderID": "order103",
        "Product": [
          {
            "Product Name": "Bowler Hat",
            "ProductID": 858383,
            "SKU": "0406654608",
            "Description": {
              "Colour": "Purple",
              "Width": 300,
              "Height": 200,
              "Depth": 210,
              "Weight": 0.75
            },
            "Price": 34.45,
            "Quantity": 2
          },
          {
            "Product Name": "Trilby hat",
            "ProductID": 858236,
            "SKU": "0406634348",
            "Description": {
              "Colour": "Orange",
              "Width": 300,
              "Height": 200,
              "Depth": 210,
              "Weight": 0.6
            },
            "Price": 21.67,
            "Quantity": 1
          }
        ]
      }
    ]
  }
}
```

And our gateway configuration transforms it to:

```json
{
  "name": "Firefly",
  "myPurpleProducts": [
    {
      "Product Name": "Bowler Hat",
      "ProductID": 858383,
      "SKU": "0406654608",
      "Description": {
        "Colour": "Purple",
        "Width": 300,
        "Height": 200,
        "Depth": 210,
        "Weight": 0.75
      },
      "Price": 34.45,
      "Quantity": 2
    }
  ]
}
```