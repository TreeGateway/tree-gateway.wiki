The treeGatewayConfig command line tool uses the [Node.js SDK](./Node-SDK) to allow gateway management through command line scripts.

Ensure that you have already installed the gateway and have an instance running:

```sh
$ npm install -g tree-gateway
$ treeGateway
```
Then, just call the treeGatewayConfig tool directly into your terminal.

To see the program help:

```sh
$ treeGatewayConfig -h
```

Note that you can provide for all commands available the following option:
  - -c (or --config): the gateway [config](./tree-gateway-Config-File) file.

The program allow you to configure:
  - the gateway;
  - middlewares;
  - apis;
  - users for the REST Apis

Once you have an instance running you can configure it. For instance, using the cli:
```sh
$ treeGatewayConfig gateway --update ./myGateway.config.json
```

If you need help for a specific command, just type:

```sh
$ treeGatewayConfig <command> -h
```

Example:
```sh
$ treeGatewayConfig apis -h
```

This will show the list with descriptions of all operations supported by ```apis``` command.


