treeGatewayConfig command line tool uses the [Node.js SDK](./Node-SDK) to allow gateway management through command line scripts.

Ensure that you have already installed the gateway:

```sh
$ npm install -g tree-gateway
```
Then, just call the treeGatewayConfig tool directly into your terminal.

To see the program help:

```sh
$ treeGatewayConfig -h
```

The program allow you to configure:
  - the gateway;
  - middlewares;
  - apis

Ex: Configuring gateway object via cli:
```sh
$ treeGatewayConfig gateway -u <userName> -p <password> -s http://localhost:8001/api-docs/json --update ./myGateway.config.json
```

To see all supported command, execute:

$ treeGatewayConfig -h
Note that for all commands available, you always need to provide:

-u (or --username): your admin username
-p (or --password): your admin user's password
-s (or --swagger): The address of the swagger file on the target tree-gateway instance serving the admin service.