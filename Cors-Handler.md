A Cors middleware is a function that receives the following parameters:
  - origin: tthe origin extracted from request.
  - callback: A callback function, following the convention: callback(error, value). The returned value is a boolean informing if origin is allowed.

Each filter must be defined on its own .js file. 

Example:

```javascript
/**
 * @param origin the origin extracted from request.
 * @param callback A callback function, following the convention: callback(error, value). Where value is
 * a boolean informing if origin is allowed.
 */
module.exports = function (origin, callback) {
    if (whitelist.indexOf(origin) !== -1) {
        callback(null, true)
    } else {
        callback(new Error('Not allowed by CORS'))
    }
};
```

You can configure a cors middleware through: 

  - Admin Rest API: ```POST /cors```
  - SDK: ```sdk.middleware.addCors(name, fileName);```
  - CLI: ```treeGatewayConfig middleware cors -a <name> ./filename.js```
