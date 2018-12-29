Alternatively the package _Silverback.Integration.Configuration_ can be used to setup the endpoints with from the `IConfiguration` provided by `Microsoft.Extensions.Configuration` (configuration usually coming either from the appsettings.json and/or the environment variables).

To do so the startup code has to be slightly adapted as follows.

```c#
public void Configure(..., IBrokerEndpointsConfigurationBuilder endpoints)
{
    endpoints
        .ReadConfig(...)
        .Connect();
```

And here is an example of configuration in the appsettings.json file:
```json
{
  "Silverback": {
    "Using": [ "Silverback.Integration.Kafka" ],
    "Inbound": [
      {
        "Endpoint": {
          "Type": "KafkaConsumerEndpoint",
          "Name": "catalog-events",
          "Configuration": {
            "AutoOffsetReset": "Earliest"
          }
        },
        "ErrorPolicies": [
          {
            "Type": "Retry",
            "MaxFailedAttempts": 5,
            "DelayIncrement": "00:00:30"
          },
          {
            "Type": "Move",
            "Endpoint": {
              "Type": "KafkaProducerEndpoint",
              "Name": "basket-failedmessages"
            }
          }
        ]
      }
    ],
    "Outbound": [
      {
        "MessageType": "IIntegrationEvent",
        "Endpoint": {
          "Type": "KafkaProducerEndpoint",
          "Name": "basket-events"
        }
      }
    ]
  }
}

```