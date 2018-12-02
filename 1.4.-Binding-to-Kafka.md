To add Kafka we need to reference **Silverback.Integration.Kafka**, add the broker to the DI and then configure the connected endpoints. 
There are of course many more configurations and possibilities than what's shown in the following code snippet. Some details are given in the dedicated [Broker Configuration](https://github.com/BEagle1984/silverback/wiki/3.-Broker-Configuration) page.

```c#
public void ConfigureServices(IServiceCollection services)
{
    ...

    services
        .AddBus()
        .AddBroker<KafkaBroker>(options => options
            .AddInboundConnector()
            .AddOutboundConnector());
    ...
}

public void Configure(..., IBrokerEndpointsConfigurationBuilder endpoints)
{
    endpoints
        .AddInbound(
            new KafkaEndpoint("basket-events")
            {
                Configuration = new Confluent.Kafka.ConsumerConfig
                {
                    BootstrapServers = "PLAINTEXT://kafka:9092",
                    ClientId = "order-service-1",
                    GroupId = "order-service"
                }
            })
        .AddInbound(
            new KafkaEndpoint("payment-events")
            {
                Configuration = new Confluent.Kafka.ConsumerConfig
                {
                    BootstrapServers = "PLAINTEXT://kafka:9092",
                    ClientId = "order-service-1",
                    GroupId = "order-service"
                }
            })
        .AddOutbound<IIntegrationEvent>(
            new KafkaEndpoint("order-events")
            {
                Configuration = new Confluent.Kafka.ProducerConfig
                {
                    BootstrapServers = "PLAINTEXT://kafka:9092",
                    ClientId = "order-service-1"
                }
            })
        .Connect();
```

`AddInbound` is used to automatically relay the incoming messages to the internal bus and they can therefore be subscribed as seen in the previous chapters.

`AddOutbound` works the other way around and subscribes to the internal bus to forward the integration messages to the message broker.