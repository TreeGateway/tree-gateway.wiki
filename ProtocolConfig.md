Configure a protocol to be used by [Tree-Gateway](./gatewayconfig) or by the [Gateway Admin API](./AdminConfig).

It supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| http | [HttpConfig](#httpconfig) | Configure the HTTP protocol.  | false |
| https | [HttpConfigs](#httpsconfig) | Configure the HTTPS protocol.  | false |

## HttpConfig

Configurations for HTTP listener.
It supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| listenPort | number | The listen port.  | true |

## HttpsConfig

Configurations for HTTPS listener.
It supports the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| listenPort | number | The listen port. | true |
| privateKey | string | Path to the private key file. | true |
| certificate | string | Path to the certificate file. | true |

Example:
```json
{
    "protocol": {
        "http": {
            "listenPort": 8000
        },
        "https": {
            "listenPort": 8001,
            "privateKey": "./server.key",
            "certificate": "./server.crt"                        
        }
    }
}
```

or 

```yml
protocol:
  http:
    listenPort: 8000
  https:
    listenPort: 8001
    privateKey: "./server.key"
    certificate: "./server.crt"
```