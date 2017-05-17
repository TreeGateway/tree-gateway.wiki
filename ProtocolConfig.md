Configure a protocol to be used by Tree-Gateway or by the Gateway Admin API.

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| http | HttpConfig | Configure the HTTP protocol.  | false |
| https | HttpConfigs | Configure the HTTPS protocol.  | false |




Example:
```json
{
    "protocol": {
        "http": {
            "listenPort": 8000
        }
    }
}