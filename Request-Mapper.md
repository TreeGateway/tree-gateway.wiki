A Request Mapper is a function that is called to map requests into log entries. This function returns a string for a given request. Tha string is used to aggregate the collected statistics.


Each request mapper middleware must be defined on its own .js file. 

Example:

```javascript
module.exports = (req) => {
    return `${req.method} - ${normalizePath(req.path)}`;
};
```

You can configure an requestMapper middleware through: 

  - Admin Rest API: ```POST /midleware/stats/request/mapper```
  - SDK: ```sdk.middleware.addStatsRequestMapper(name, fileName);```
  - CLI: ```treeGatewayConfig middleware statsRequestMapper -a <name> ./filename.js```

Tree Gateway provide some request mapper middlewares for common tasks already included in its distribution. Check the list [here](Provided-Middlewares#stats-request-mappers).