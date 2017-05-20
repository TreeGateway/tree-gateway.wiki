A Request Interceptor is a function that receives two request objects as parameters. Both of them follow the [express](http://expressjs.com) contract for the request object.

  - The first parameter represents the request that is being created by the proxy engine targeting the destination API.
  - The second parameter represents the request received by the gateway from the client.
     
Each interceptor must be defined on its own .js file. 

Example:

```javascript
/**
 * Where proxyReq and originalReq are request objects that follows the [express](http://expressjs.com) contract.
 * @param proxyReq the request that is being created by the proxy engine targeting the destination API.
 * @param originalReq the request received by the gateway from the client.
 */
module.exports = function(proxyReq, originalReq) {
   // you can update headers
   proxyReq.headers['Content-Type'] = 'text/html';
   // you can change the method
   proxyReq.method = 'GET';
   // you can munge the bodyContent.
   proxyReq.bodyContent = proxyReq.bodyContent.replace(/losing/, 'winning!');
   return proxyReq;
};
```

You can configure a request interceptor middleware through: 

  - Admin Rest API: ```POST /midleware/interceptors/request```
  - SDK: ```sdk.middleware.addRequestInterceptor(name, fileName);```
  - CLI: ```treeGatewayConfig middleware requestInterceptor -a <name> ./filename.js```
