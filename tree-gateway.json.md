Thins is the Server config descriptor, and support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| database | [RedisConfig](./RedisConfig) | Configurations for gateway database (REDIS). | true |
| gateway | [GatewayConfig](./gatewayconfig) | The default gateway configuration. | false |
| middlewarePath | string | Folder where the gateway will install its middleware functions. | false |
| rootPath | string | The root folder where the gateway will use as its work dir. | false |

Example:
```json
{
    "rootPath": ".",
    "database": {
        "standalone": {
            "host": "{REDIS_PORT_6379_TCP_ADDR}",
            "port": "{REDIS_PORT_6379_TCP_PORT}"
        }
    }
}
```