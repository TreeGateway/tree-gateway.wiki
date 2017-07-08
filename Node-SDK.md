The node SDK allow you to programmatically configure tree-gateway.

Example:
```typescript
const fs = require('fs-extra')
const SDK = require('tree-gateway/admin/config/sdk')
const config = require("./tree-gateway.json");
 
SDK.initialize(config.gateway)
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

This SDK is initialized receiving the tree-gateway config object.
The SDK, internaly, will call the gateway [Admin Rest API](./Admin-Rest-API) in the host configured by the ```admin.apiDocs.host``` configuration property, or ```localhost``` by default.

The Node SDK also include typescript definitions (*.d.ts files) for Typescript users.
