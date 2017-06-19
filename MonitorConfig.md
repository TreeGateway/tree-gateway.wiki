Describes a Monitor configuration. It can be configured inside [GatewayConfig](./gatewayconfig).

A Monitor is an scheduled agent that can collect some kind of stats data periodically. Tree Gateway delivery two embeded Monitors: ```CpuMonitor``` and ```MemMonitor```.

MonitorConfig support the following properties:

| Property | Type | Description | Required |
| -------- | ---- | ----------- | -------- |
| name | string | name of the monitor. Can be ```cpu``` or ```mem``` | true |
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

or 

```yml
monitor:
- name: cpu
  statsConfig:
    granularity:
      duration: 1 minute
      ttl: 2 days
- name: mem
  statsConfig:
    granularity:
      duration: 1 minute
      ttl: 2 days
```