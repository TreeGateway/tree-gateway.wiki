A Throttling KeyGenerator middleware is a function that creates a key for the throttling engine identify the source of the request. It receives the following parameters:

  - request: The request received by the Gateway from the user.
     
Each middleware must be defined on its own .js file. 

Example:

```javascript
/**
 * @param request The request received by the Gateway from the user.
 */
module.exports = function (request) {
    return request.ip;
};
```

The above function is the default function used as key generator for the throttling.

You can configure a request interceptor middleware through: 

  - Admin Rest API: ```POST /midleware/interceptors/request```
  - SDK: ```sdk.middleware.addRequestInterceptor(name, fileName);```
  - CLI: ```treeGatewayConfig middleware requestInterceptor -a <name> ./filename.js```
