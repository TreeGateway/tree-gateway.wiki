When tree-gateway starts, it uses the [tree-gateway Config File](./tree-gateway-Config-File) to load the initial configuration needed. 

When yuo start the gateway, you can inform the location of this config file

```sh
$ treeGateway -c ./tree-gateway.yaml
```

If you do not inform any file, the gateway will try to find one with the name ```tree-gateway.json``` or ```tree-gateway.yaml``` located in the directory where you start the gateway. If no config file exists, the gateway will start with its default configurations and will save a file ```./tree-gateway.yaml``` that will contains all default configurations.

The most important information in this configuration file is the Database location. After this first step, the gateway can ask the database for all the other configurations, such as:

  - **the gateway itself** - which kind os services are enabled / monitors / protocols and ports for the listening services / loggers etc;
  - **the admin users** - Who can access the configuration services;
  - **the installed middlewares** - To extend gateway features / listen and handle events etc;
  - **and all API configurations** - The main purpose of the gateway: to route, secure and manage your APIs.

So, all of those configurations are inserted directly into the config database. If you change a configuration (regardless of which is), messages are sent to all cluster nodes to inform the new values. This happens without any need for a gateway restart (we can call it a hot-configuration-deploy). We provide 3 different ways to you manage all of those configurations: 

  - Use the [Admins REST API](./Admin-Rest-API);
  - Use the [Node JS SDK](./Node-SDK);
  - Use the [CLI](./cli) admin.

In order to interact with the Gateway REST Api you must also create a first user/password.

To create this fisrt user, you must use the [CLI](./cli) tool (treeGatewayConfig). 