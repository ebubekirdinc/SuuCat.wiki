# Welcome to the SuuCat wiki!

You'll find here all the information you need to know about the SuuCat project.

This project is a collection of microservices that provide a set of functionalities 
for managing online IQ tests.     
Each microservice is implemented as a separate .NET 7 application, 
and communicates with the others using message queues.    

The project is built using .NET 7, and uses a several databases like PostgreSQL, MongoDB for data storage.

Development is still in progress.

 [Getting Started](https://github.com/ebubekirdinc/SuuCat/wiki/GettingStarted)  

 [Saga Orchestration with MassTransit and RabbitMq](https://github.com/ebubekirdinc/SuuCat/wiki/SagaOrchestration)

 [Eventual Consistency with RabbitMq](https://github.com/ebubekirdinc/SuuCat/wiki/EventualConsistency)

 [Distributed Logging with ElasticSearch, Kibana and SeriLog](https://github.com/ebubekirdinc/SuuCat/wiki/DistributedLogging)

 [Health Check with WatchDogs](https://github.com/ebubekirdinc/SuuCat/wiki/HealthCheck)

## Todos ## 
- Eventual Consistency with Change Data Capture(CDC) and Outbox pattern (Debezium)
- Outbox/Inbox patterns for inter-service communication
- Integration Tests with Consumer Driven Contracts (Pact)


## Contributing
:star: Star this project on GitHub - it's the first step to become a SuuCat supporter!
 
Contributions are welcome! If you find a bug or have an idea for a new feature, please open an issue or submit a pull request.
 