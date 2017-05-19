The node SDK allow you to programmatically configure tree-gateway.

Example:
```typescript
const fs = require('fs-extra')
const SDK = require('tree-gateway/admin/config/sdk')
const swaggerUrl = "http://localhost:8001/api-docs/json";
 
SDK.initialize(swaggerUrl, 'username', 'password'))
  .then(sdk => {
        const pathApi = './test/data/apis/';
        
        // read all apis config files from a test folder and install it 
        fs.readdirAsync(pathApi)
            .then((files) => { 
                const promises = files.map(file => fs.readJsonAsync(pathApi+file));
                return Promise.all(promises);
            })
            .then((apis: any[]) => {
                const promises = apis.map(apiConfig => sdk.apis.addApi(apiConfig));
                return Promise.all(promises);
            })
            .then((apis) => {
                console.log('All APIs found on folder '+pathApi+' installed.');
            })
            .catch(reject);
  })
  .catch(error => {
      console.error('Error initializing Tree Gateway SDK': error.message);
  });
```

This SDK is initialized receiving an URL to the swagger file of the tree-gateway API, the admin user and its password.
The SDK, internaly, will call the gateway [Admin Rest API](./Admin-Rest-API) from the instance pointed by the received swagger file to perform all tasks.

The Node SDK also include typescript definitions (*.d.ts files) for Typescript users.
