This is the Gateway config descriptor. It can be configured inside [tree-gateway.json](./tree-gateway.json) file or passed directly to ```SDK.gateway.updateConfig()``` method.

It support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| protocol | [ProtocolConfig](./ProtocolConfig) | The gateway protocol configuration.  | true |
| underProxy | boolean | If we are behind a reverse proxy (Heroku, Bluemix, AWS if you use an ELB, custom Nginx setup, etc). | false |
| logger | [LoggerConfig](./LoggerConfig) | Configurations for gateway logger. | false |
| accessLogger | [AccessLoggerConfig](./AccessLoggerConfig) | Configurations for gateway access logger. | false |
| statsConfig | [StatsConfig](./StatsConfig) | Configurations for gateway access logger. | false |
| monitor | [MonitorConfig](./MonitorConfig)[] | Create monitors to actively collect some stats. | false |
| admin | [AdminConfig](./AdminConfig) | If provided, Configure the admin service for the gateway. | false |
| cors | [CorsConfig](./CorsConfig) | Configure default [cors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) support for API requests.  It can be configured also in the API configuration. | false |

Example:
```json
{
    "gateway": {
        "protocol": {
            "http": {
                "listenPort": 8000
            }
        },
        "admin": {
            "protocol": {
                "http": {
                    "listenPort": 8001
                }
            },
            "accessLogger": {
                "msg": "HTTP {{req.method}} - {{res.statusCode}} - {{req.url}} ({{res.responseTime}}ms) ",
                "console": {
                    "timestamp": true,
                    "colorize": true
                }
            },
            "userService": {
                "jwtSecret": "secret"
            }
        },
        "logger": {
            "level": "info",
            "console": {
                "colorize": true
            },
            "file": {
                "timestamp": true,
                "outputDir": "./logs",
                "json": false, 
                "prettyPrint": true 
            }
        },
        "monitor": [
            {
                "name": "cpu",
                "statsConfig": {
                    "granularity": {
                        "duration": "1 minute",
                        "ttl": "2 days"
                    }
                }            
            }
        ]
    }
} 
```