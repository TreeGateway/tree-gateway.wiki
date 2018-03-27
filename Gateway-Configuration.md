The gateway configurations are persisted inside the redis database and can be altered through the Admin REST API, Node SDK or CLI tool.

Lets show here how to read or change the gateway config using the CLI tool.

## Reading Gateway configuration

You can run the following command to retrieve the gateway config and save it in a file called `gateway.yaml`:

```sh
treeGatewayConfig gateway --get > gateway.yaml
```

If you prefer JSON:

```sh
treeGatewayConfig gateway --get json > gateway.json
```

It will return something like:

```yaml
underProxy: false
protocol:
    http:
        listenPort: 8000
admin:
    protocol:
        http:
            listenPort: 8001
    accessLogger:
        msg: 'HTTP {{req.method}} - {{res.statusCode}} - {{req.url}} ({{res.responseTime}}ms)'
        console:
            timestamp: true
            colorize: true
        file:
            timestamp: true
            json: false
            prettyPrint: true
            outputDir: ./logs
    userService:
        jwtSecret: baf36534-b9db-4fc8-9aee-5574f07f19b1
    apiDocs:
        path: api-docs
logger:
    level: info
    console:
        colorize: true
    file:
        timestamp: true
        outputDir: ./logs
        json: false
        prettyPrint: true
accessLogger:
    msg: 'HTTP {{req.method}} - {{res.statusCode}} - {{req.url}} ({{res.responseTime}}ms)'
    console:
        timestamp: true
        colorize: true
    file:
        timestamp: true
        json: false
        prettyPrint: true
        outputDir: ./logs
healthcheck: /healthcheck
```

## Writing Gateway configuration

You can then change anything in the `gateway.yaml` file and then update the gateway with that configuration, running:

```sh
treeGatewayConfig gateway --update gateway.yaml
```

Now, take a look at [GatewayConfig](./GatewayConfig) to see all supported configuration options.