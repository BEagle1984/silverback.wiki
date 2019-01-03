The endpoint object contains all information that identify the topic/queue that is being connected and all the configurations. The endpoint object is therefore very specific and every broker type will define it's own implementation of `IEndpoint`.

# Kafka

Silverback.Integration.Kafka uses two different classes to specify inbound and outbound endpoints configuration.

## KafkaProducerEndpoint

Used for outbound endpoints, exposes the following properties:

Property | Description
:-- | :--
Name | _(inherited from `IEndpoint`)_ The name of the topic. This is set in the constructor.
Serializer | _(inherited from `IEndpoint`)_ The `IMessageSerializer` to be used to serialize/deserialize the messages. The default is a `JsonMessageSerializer` using UTF-8 encoding.
Configuration | An instance of `Confluent.Kafka.ProducerConfig`. See [confluent-kafka-dotnet project](https://github.com/confluentinc/confluent-kafka-dotnet) for details.

```c#
new KafkaProducerEndpoint("silverback-examples-events")
{
     Configuration = new Confluent.Kafka.ProducerConfig
     {
         BootstrapServers = "PLAINTEXT://kafka:9092",
         ClientId = "ClientTest"
    }
}
```

## KafkaConsumerEndpoint

Used for inbound endpoints, exposes the following properties:

Property | Description
:-- | :--
Names | The name of the topics (multiple ones can be specified). This is set in the constructor.
Serializer | _(inherited from `IEndpoint`)_ The `IMessageSerializer` to be used to serialize/deserialize the messages. The default is a `JsonMessageSerializer` using UTF-8 encoding.
Configuration | An instance of `Confluent.Kafka.ConsumerConfig`. See [confluent-kafka-dotnet project](https://github.com/confluentinc/confluent-kafka-dotnet) for details.
CommitOffsetEach | Defines the number of message processed before committing the offset to the server. The most reliable level is 1 but it reduces throughput.
ConsumerThreads | The amount of threads to be started to consumer the endpoint. The default is 1. Each thread will hold a dedicated instance of `Confluent.Kafka.Consumer` and open its own connection to the message broker.
ReuseConsumer | If set to `true` it will reuse an instance of the `Confluent.Kafka.Consumer` with the same settings when possible, actually using the same consumer to subscribe to multiple topics. The default value is `false` and it means that a connection will be opened per each consumer or inbound connector. Note that it is not possible to set this to `true` while `ConsumerThread` is set to a value greater than 1.

```c#
new KafkaConsumerEndpoint("silverback-examples-events", "silverback-examples-something")
{
     ConsumerThreads = 3,
     Configuration = new Confluent.Kafka.ConsumerConfig
     {
         BootstrapServers = "PLAINTEXT://kafka:9092",
         ClientId = "ClientTest",
         GroupId = "advanced-silverback-consumer",
         EnableAutoCommit = false,
         AutoCommitIntervalMs = 5000,
         StatisticsIntervalMs = 60000,
         AutoOffsetReset = Confluent.Kafka.AutoOffsetResetType.Earliest
    }
}
```