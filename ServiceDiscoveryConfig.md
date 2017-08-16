Configure  [service discovery providers](./Service-Discovery-Provider) to the gateway. This providers can be used by API's serviceDiscovery routers.

The Configuration has the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| provider | [MiddlewareConfig](./MiddlewareConfig)[] | The Provider middleware configuration. | true |

Example:
```json
{
    "serviceDiscovery": [
        {
            "provider": {
                "name": "consul",
                "options": {
                    "host": "localhost",
                    "port": 8500,
                    "defaults": {
                        "wait": "3 minutes"
                    } 
                }
            }
        }
    ]
}
```

or 

```yml
serviceDiscovery:
    provider:
        - name: consul
            options:
                host: localhost
                port: 8500
                defaults: 
                    wait: 3 minutes
```

### Pre Defined Providers

Tree Gateway provide some [serviceDiscovery providers](./Routing-Middlewares) to integrate to common service discovery tools like consul.