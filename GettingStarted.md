## Getting Started

To get started with this project, you will need to have .NET 7 and Databases installed on your local machine.   
Once you have those installed, follow these steps:  

The following tools will be needed to run the project

* [Rider](https://www.jetbrains.com/rider/) or [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/)
* [.Net Core 7 or later](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
* [Docker Desktop](https://www.docker.com/products/docker-desktop)
* [DBeaver](https://dbeaver.io/)

1. Clone the repository to your local machine under /SuuCat directory
 ```console
git clone https://github.com/ebubekirdinc/SuuCat.git

```
2. Install dependencies:
```console
cd SuuCat
dotnet restore
```
3. Run these commands on terminal to start the databases on Docker:  
Later these commands will be replaced with docker-compose file.  

**IdentityDb**
```console 
docker run -d --name identityDb -p 5432:5432 -e "POSTGRES_USER=admin" -e "POSTGRES_PASSWORD=admin1234" -e "POSTGRES_DB=IdentityDb" 
-e "PGDATAIdentityDb=/var/lib/postgresql/identityDb/data/pgdata" -v /custom/mount:/var/lib/postgresql/identityDb/data postgres
```
**AssessmentDb**
```console 
docker run -d --name assessmentDb -p 5433:5432 -e "POSTGRES_USER=admin" -e "POSTGRES_PASSWORD=admin1234" -e "POSTGRES_DB=AssessmentDb" 
-e "PGDATA=/var/lib/postgresql/assessmentDb/data/pgdata" -v /custom/mount:/var/lib/postgresql/assessmentDb/data postgres
```
**AccountDB**
```console 
docker run -d --name accountDb -p 5434:5432 -e "POSTGRES_USER=admin" -e "POSTGRES_PASSWORD=admin1234" -e "POSTGRES_DB=AccountDb" 
-e "PGDATAAccountDb=/var/lib/postgresql/accountDb/data/pgdata" -v /custom/mount:/var/lib/postgresql/accountDb/data postgres
```
**OrderDB**
```console 
docker run -d --name orderDb -p 5435:5432 -e "POSTGRES_USER=admin" -e "POSTGRES_PASSWORD=admin1234" -e "POSTGRES_DB=OrderDB" 
-e "PGDATAOrderDB=/var/lib/postgresql/orderDb/data/pgdata" -v /custom/mount:/var/lib/postgresql/orderDb/data postgres
```
**SubscriptionDB**
```console 
docker run -d --name subscriptionDB -p 5437:5432 -e "POSTGRES_USER=admin" -e "POSTGRES_PASSWORD=admin1234" -e "POSTGRES_DB=SubscriptionDB" 
-e "PGDATASubscriptionDB=/var/lib/postgresql/subscriptionDB/data/pgdata" -v /custom/mount:/var/lib/postgresql/subscriptionDB/data postgres
```
**StateMachineDB**
```console 
docker run -d --name stateMachineDB -p 5436:5432 -e "POSTGRES_USER=admin" -e "POSTGRES_PASSWORD=admin1234" -e "POSTGRES_DB=StateMachineDB" 
-e "PGDATAStateMachineDB=/var/lib/postgresql/stateMachineDB/data/pgdata" -v /custom/mount:/var/lib/postgresql/stateMachineDB/data postgres
```
4. Run this Docker compose command on terminal to start the ElasticSearch and Kibana on Docker:  
   Later these commands will be replaced with docker-compose file.  
```console 
docker compose up
```
```dockerfile
version: '3.1'

services:

  elasticsearch:
   container_name: elasticsearch_compose
   image: docker.elastic.co/elasticsearch/elasticsearch:7.9.2
   ports:
    - 9200:9200
   volumes:
    - elasticsearch-data:/var/lib/elasticsearch/data
   environment:
    - xpack.monitoring.enabled=true
    - xpack.watcher.enabled=false
    - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    - discovery.type=single-node
   networks:
    - elastic

  kibana:
   container_name: kibana
   image: docker.elastic.co/kibana/kibana:7.9.2
   ports:
    - 5601:5601
   depends_on:
    - elasticsearch
   environment:
    - ELASTICSEARCH_URL=http://localhost:9200
   networks:
    - elastic
  
networks:
  elastic:
    driver: bridge

volumes:
  elasticsearch-data:
   driver: local

```
5. Run this command on terminal to start the RabbitMQ on Docker:  
   Later these commands will be replaced with docker-compose file.  
**RabbitMq**
```console
docker run -d -p 15672:15672 -p 5672:5672  --name rabbitMq -e RABBITMQ_DEFAULT_USER=user -e RABBITMQ_DEFAULT_PASS=password rabbitmq:3.11.7-management
```
6. After starting Docker Desktop you will be able to see the containers.   

![Docker desktop running containers](images/dockerdesktop_running_containers.png)

   You can also check the containers on terminal with the following command:  
```console
docker ps
```
![Docker ps command](images/docker_ps_command.png)   

7. Debug each project with Rider or Visual Studio.  
Then you can see the swagger pages of the microservices.
  
> **Identity** Microservice [https://localhost:5001/swagger/index.html](https://localhost:5001/swagger/index.html)  

> **Assessment** Microservice [https://localhost:5002/swagger/index.html](https://localhost:5002/swagger/index.html) 
 
> **Account** Microservice [https://localhost:5004/swagger/index.html](https://localhost:5004/swagger/index.html)  

> **Subscription** Microservice [https://localhost:5006/swagger/index.html](https://localhost:5006/swagger/index.html)  

> **Payment** Microservice [https://localhost:5008/swagger/index.html](https://localhost:5008/swagger/index.html)  

> **Discount** Microservice [https://localhost:5010/swagger/index.html](https://localhost:5010/swagger/index.html)  

> **Notification** Microservice [https://localhost:5012/swagger/index.html](https://localhost:5012/swagger/index.html)  

> **Order** Microservice [https://localhost:5014/swagger/index.html](https://localhost:5014/swagger/index.html)     
  

* Use the following url to see the health status of each microservice  
**HealthCheck**  [https://localhost:5100/healthchecks-ui#/healthchecks](https://localhost:5100/healthchecks-ui#/healthchecks)    
Click on the **Expand All** button to see the details of the health status of each microservice.  

[//]: # (  ![health_check_expanded]&#40;images/health_check_expanded.png&#41;)

  ![health_check_collapsed](images/health_check_collapsed.png)     


* Proceed to  [http://localhost:9200/](http://localhost:9200/) to get to the **ElasticSearch** page.  
If you see the following screen, it means that ElasticSearch is up and running.  

![elastic_up](images/elastic_up.png)  

* Use the following url to see the logs of each microservice on **Kibana**.   
> [http://localhost:5601/app/home#/](http://localhost:5601/app/home#/)   

Use default credentials to login to Kibana.  

> user: elastic  
> password: changeme

Then click on **Discover** button to see the logs of each microservice.

![kibana_up](images/kibana_up.png)

* Also check the following url to see the **RabbitMq** management page.   
> [http://localhost:15672/](http://localhost:15672/)  

With the following credentials you can login to RabbitMq.:
> user: user  
> password: password

![rabbit_up](images/rabbit_up.png)
