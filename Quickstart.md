# Quickstart

## 1. Enabling the bus

The first mandatory step to start using Silverback is to register the internal bus services with the .net core dependency injection.

```c#
public void ConfigureServices(IServiceCollection services)
{
    ...

    services.AddBus()
```

## 2. Publish/Subscribe 

First of all we need to create a message class. All you need to do is to implement the empty `IMessage` interface (or derived interfaces, more about his in the MessageTypes page).

```c#
using Silverback.Messaging.Messages;

public class SampleMessage : IMessage
{
    public string Content { get; set; }
}

```

To publish the message you just need an instance of `IPublisher` (or derived interfaces, more about his in the MessageTypes page).

```c#
using Silverback.Messaging.Publishing;

public class PublishingService
{
    private readonly IPublisher _publisher;

    public MyService(IPublisher publisher)
    {
        _publisher = publisher;
    }

    public async Task PublishSomething()
    {
        await _publisher.PublishAsync(new SampleMessage 
        { 
            Content = "whatever"
        });
    }
}

```

Now all is left to do is write a subscriber method and register the subscribing class with the DI container.

```c#
using Silverback.Messaging.Subscribers;

public class SubscribingService : ISubscriber
{
    [Subscribe]
    public async Task OnMessageReceived(SampleMessage message)
    {
        // ...your message handling loging...
    }
}

```
```c#
public void ConfigureServices(IServiceCollection services)
{
    ...

    services
        .AddBus()
        .AddScoped<ISubscriber, SubscribingService>();
```

The subscribed method can be either synchronous or asynchronous and it must have a single parameter of type `IMessage` or derived type. The library will figure out which method is to be called for which message according to the type of the parameter.

A subscribed method can optionally return an `IMessage` or an `IEnumerable<IMessage>`, it that case the returned messages are automatically republished to the internal bus.

Note that the subscribing class has to be registered as `ISubscriber` to work with Silverback.

For this use case you only need **Silverback.Core**.

## 3. DDD and Domain Events

A domain entity has to implement the `IDomainEntity` interface (or you can just extend the `Silverback.Domain.Entity` class).

```c#
using Silverback.Domain;

    public class Basket : Entity, IAggregateRoot
    {
        private readonly List<BasketItem> _items = new List<BasketItem>();

        private Basket()
        {
        }

        [Key]
        public int Id { get; private set; }
        public IEnumerable<BasketItem> Items => _items.AsReadOnly();
        public Guid UserId { get; private set; }
        public DateTime Created { get; private set; }
        public DateTime? CheckoutDate { get; private set; }

        public static Basket Create(Guid userId)
        {
            return new Basket
            {
                UserId = userId,
                Created = DateTime.UtcNow
            };
        }

    ...

    public void Checkout()
    {
        CheckoutDate = DateTime.UtcNow;

        AddEvent<BasketCheckoutEvent>();
    }
}
```

The `AddEvent<TEvent>()` method adds the domain event to the `IDomainEntity` events collection, to be published by the when the entity is saved.

To enable this mechanism we just need to override the various `SaveChanges` methods to plug-in the `DbContextEventsPublisher`.

```c#
public class ShopDbContext : DbContext
{
    private readonly IEventPublisher<IEvent> _eventPublisher;

    public ShopDbContext(IEventPublisher<IEvent> eventPublisher)
    {
        _eventPublisher = eventPublisher;
    }

    public ShopDbContext(DbContextOptions options, IEventPublisher<IEvent> eventPublisher) : base(options)
    {
        _eventPublisher = eventPublisher;
    }

    public override int SaveChanges() => SaveChanges(true);

    public override int SaveChanges(bool acceptAllChangesOnSuccess) =>
        DbContextEventsPublisher.ExecuteSaveTransaction(this, () => base.SaveChanges(acceptAllChangesOnSuccess), _eventPublisher);

    public override Task<int> SaveChangesAsync(CancellationToken cancellationToken = default) =>
        SaveChangesAsync(true, cancellationToken);

    public override Task<int> SaveChangesAsync(bool acceptAllChangesOnSuccess, CancellationToken cancellationToken = default) =>
        DbContextEventsPublisher.ExecuteSaveTransactionAsync(this, () => base.SaveChangesAsync(acceptAllChangesOnSuccess, cancellationToken), _eventPublisher);
}
```

For this use case you need of course **Silverback.Core.EntityFrameworkCore**.

## 4. Adding Kafka

To add Kafka we need to reference **Silverback.Integration.Kafka**, add the broker to the DI and then configure the connected endpoints. 
There are of course many more configurations and possibilities than what's shown in the following code snippet. Some details are given in the dedicated BrokerConfiguration page.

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
        .AddInbound(new KafkaEndpoint("basket-events")
            {
                Configuration = new KafkaConfigurationDictionary
                {
                    {"bootstrap.servers", "PLAINTEXT://kafka:9092"},
                    {"client.id", "order-service"},
                    {"group.id", "order-group" }
                }
            })
        .AddInbound(new KafkaEndpoint("payment-events")
            {
                Configuration = new KafkaConfigurationDictionary
                {
                    {"bootstrap.servers", "PLAINTEXT://kafka:9092"},
                    {"client.id", "order-service"},
                    {"group.id", "order-group" }
                }
            })
        .AddOutbound<IIntegrationEvent>(new KafkaEndpoint("order-events")
            {
                Configuration = new KafkaConfigurationDictionary
                {
                    {"bootstrap.servers", "PLAINTEXT://kafka:9092"},
                    {"client.id", "order-service"}
                }
            })
        .Connect();
```

The inbound messages are automatically relayed to the internal bus and can therefore be subscribed as seen in the previous snippets.

## 5. Translating messages

The Silverback framework can publish only messages implementing `IIntegrationMessage` to the message broker. This is meant to let you easily define and determine which messages are to be exported.

It is furthermore not uncommon to be willing to slightly transform the internal message before exporting it to the outside world (e.g. you may not want to export the full entity related to the domain event). You can easily achieve this with a subscribed method that returns a new `IIntegrationMessage`.

```c#
[Subscribe]
IMessage MapCheckoutEvent(CheckoutDomainEvent message) => new CheckoutIntegrationEvent
{
    UserId = message.Source.UserId,
    Total = mesage.Source.Total,
    ...
};
```