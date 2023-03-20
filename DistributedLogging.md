In order to track the flow of events among various services, distributed logging is a crucial component   
of microservices design. Applications are divided into smaller, independent services in a microservices environment,   
and these services interact with one another over a network. To obtain insights into the behavior and performance of the system,   
log data from each service must be gathered and examined.

Distributed tracking entails collecting log information from various services and consolidating it in one place.   
A logging framework that allows distributed tracing, like **ElasticSearch**, **Kibana**, is typically used to accomplish this.   
These frameworks offer APIs that enable programmers to instrument their applications to record trace data,   
which contains details about the system's requests and replies.

By capturing trace data from multiple services, distributed logging enables developers to identify the **root cause**   
of issues and optimize the performance of the system as a whole. It also enables to watch the system in real-time   
and address problems as they come up.

Distributed logging, though, can also present some difficulties. For instance, the sheer amount of log data that   
microservices produce can be overwhelming, making it challenging to handle and analyze.   
Additionally, logging infrastructure must be dependable and scalable, which can be difficult to execute,   
in order to collect log data from numerous services.

In SuuCat project, we have implemented distributed logging with **ElasticSearch**, **Kibana** and **SeriLog**.  
SeriLog is a logging framework that allows distributed tracing in .NET.  
ElasticSearch is a distributed, open source search and analytics engine for all types of data.  
Kibana is an open source data visualization plugin for ElasticSearch.

You can run this Docker compose command on terminal to start the ElasticSearch and Kibana on Docker:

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
 
> docker compose up


Then proceed to  [http://localhost:9200/](http://localhost:9200/) to get to the **ElasticSearch** page.  
If you see the following screen, it means that ElasticSearch is up and running.  


![elastic_up](images/elastic_up.png)

 Use the following url to see the logs of each microservice on **Kibana**.
> [http://localhost:5601/app/home#/](http://localhost:5601/app/home#/)

You can use default credentials to login to Kibana.

> user: elastic  
> password: changeme

Then click on **Discover** button to see the logs of each microservice.

![kibana_up](images/kibana_up.png)

A process can from start to end can be tracked with the help of **CorrelationId**.  

![correlationId](images/correlationId.png)
