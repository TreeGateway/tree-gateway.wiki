Thins describes a Monitor configuration. It can be configured inside [GatewayConfig](./gatewayconfig).

A Monitor is an scheduled agent that can collect some kind of stats data periodically. Tree Gateway delivery two embeded Monitors: ```CpuMonitor``` and ```MemMonitor```, but is possible to define your own Monitor, installing a middleware.

MonitorConfig support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| name | string | name of the monitor. Can be ```cpu```, ```mem``` or a name of a custom middleware installed | true |
| statsConfig | [StatsConfig](./StatsConfig) | Configuration for stats collection | true |

Example:
```json
{
    "monitor": [
        {
            "name": "cpu",
            "statsConfig": {
                "granularity": {
                    "duration": "1 minute",
                    "ttl": "2 days"
                }
            }
        }, 
        {
            "name": "mem",
            "statsConfig": {
                "granularity": {
                    "duration": "1 minute",
                    "ttl": "2 days"
                }
            }            
        }
    ]
}
```