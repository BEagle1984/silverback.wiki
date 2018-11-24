Silverback is a simple framework to build reactive, event-driven, microservices.

Let's have a look at each of its packages, available *(soon)* on nuget.org:
* **Silverback.Core**: It implements a very simple, yet very effective, publish/subscribe in-memory bus that can be used to decouple the software parts and easily implement a Domain Driven Design approach.
* **Silverback.Core.EntityFrameworkCore**: Adds the ability to fire the domain events as part of the SaveChanges transaction.
* **Silverback.Integration**: Contains the message broker and connectors abstraction. This allows inbound or outbound connectors to be attached to a message broker to either export some events/commands/messages to other microservices or react to the messges fired by other microservices in a transparent manner, since the connectors are attached to the internal bus.
* **Silverback.Integration.EntityFrameworkCore**: Allows the publishing of the outbound messages to be deferred, saving them in a temporary table mapped to a DbSet. This enables fully transactional messaging (your local changes are saved in the same transaction as the outbound messages).
* **Silverback.Integration.Kafka**: An implmentation of Silverback.Integration for the popular Apache Kafka message broker. It internally uses the Confluent.Kafka client.

Have a look at the [Quickstart](https://github.com/BEagle1984/silverback/wiki/1.-Quickstart) to see how simple it is to start working with it and how much you can achieve with very few lines of code.