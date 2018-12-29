The inbound connector is used to automatically consume a topic/queue and relay the messages to the internal bus. Multiple implementations are available, offering a variable degree of reliability.

## Basic

The basic `InboundConnector` is very simple and just forwards the consumed messages to the internal bus. If no exception is thrown, the message is committed and the next one is consumed.

```c#
public void ConfigureServices(IServiceCollection services)
{
    ...

    services
        .AddBus()
        .AddBroker<KafkaBroker>(options => options
            .AddInboundConnector());
    ...
}

public void Configure(..., IBrokerEndpointsConfigurationBuilder endpoints)
{
    endpoints
        .AddInbound(
            new KafkaEndpoint("basket-events")
            {
                ...
            })
        .Broker.Connect();
```

## Logged

This `LoggedInboundConnector` will store the unique identifier of the processed messages into a database table to prevent double processing.

The `DbContext` must include a `DbSet<InboundMessage>`.

```c#
public void ConfigureServices(IServiceCollection services)
{
    ...

    services
        .AddBus()
        .AddBroker<KafkaBroker>(options => options
            .AddDbInboundConnector<MyDbContext>());
    ...
}

public void Configure(..., IBrokerEndpointsConfigurationBuilder endpoints)
{
    endpoints
        .AddInbound(
            new KafkaEndpoint("basket-events")
            {
                ...
            })
        .Broker.Connect();
```

## Error Handling

If an exceptions is thrown by the methods consuming the incoming messages (subscribers) the consumer will stop, unless some error policies are defined.

Policy | Description
:-- | :--
Skip | This is the simplest policy: just ignore the message and go ahead.
Retry | Define how many times and at which interval to retry to process the message. Be aware that this will block the consumer.
Move | Used to re-publish the message to the specified endpoint, this policy is very flexible and allow quite a few scenarios: move to same topic to retry later on without blocking, move to a retry topic to delay the retry or move to a failed messages topic. The message can also be transformed, to allow adding useful information (e.g. source, error type, etc.) that will allow for better handling while reprocessing.
Chain | Combine different policies, for example to move the message to a dead letter after some retries.

```c#
protected override void Configure(IBrokerEndpointsConfigurationBuilder endpoints)
{
    endpoints
        .AddInbound(
            new KafkaConsumerEndpoint("some-events")
            {
                ...
            },
            policy => policy.Chain(
                policy.Retry(5, TimeSpan.FromSeconds(10)),
                policy.Move(new KafkaProducerEndpoint("bad-messages")
                    {
                        ...
                    }
                )))
        .Broker.Connect();

}
```

Use `ApplyTo` and `Exclude` methods to decide which exceptions must be handled by the error policy or take advantage of  `ApplyWhen` to specify a custom apply rule.

```c#
policy.Move(new KafkaProducerEndpoint("same-endpoint") { ... })
    .Exclude<MyException>()
    .ApplyWhen((msg, ex) => msg.FailedAttempts < 10)
```
