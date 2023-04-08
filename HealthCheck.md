Health checks are an essential aspect of microservices architecture.   
A health check is a procedure that helps to determine if a microservice is functioning correctly or not.   
It involves checking various aspects of the microservice, such as the network connectivity, dependencies,   
and resources that the microservice uses.   

Following are some reasons why health tests are crucial in microservices architecture:

* **Improved Reliability:**   
Health checks enable the microservices to be more reliable by providing real-time information  
about the health of the microservices. When a microservice fails, the health check can quickly   
detect the failure and notify the relevant parties, allowing them to take corrective measures.  


* **Better Monitoring:**   
  Health checks can offer comprehensive data on how the microservices are performing.  
This data can be used to track and evaluate the microservices' functionality over time  
and spot problems before they get out of hand.   


* **Faster Issue Resolution:**   
By identifying problems with the microservices rapidly, health checks can help shorten the time   
it takes to fix problems. As a result of the development teams' ability to identify problems in real time,  
downtime can be avoided and the effect on users is minimized.

In our project, we have implemented health checks for each microservice.  
For example, the following is the health check of the **Identity** microservice, which is obtained by sending a GET request to the following URL: 

> **https://localhost:5001/hc**

```json
{
  "status": "Healthy",
  "totalDuration": "00:00:00.0017412",
  "entries": {
    "masstransit-bus": {
      "data": {
        "Endpoints": {
          "rabbitmq://localhost/EBU_Identity_bus_wbdyyyn5mqyxwpmkbdp184fzb9?temporary=true": {
            "status": "Healthy",
            "description": "ready (not started)"
          }
        }
      },
      "description": "Ready",
      "duration": "00:00:00.0015457",
      "status": "Healthy",
      "tags": [
        "ready",
        "masstransit"
      ]
    }
  }
}
```

Health check of each microservice can be accessed similarly.  

But in order to see the health status of all microservices at once, we have implemented a health check project.  

![health_check_project](images/health_check_project.png)

**endpoints.MapHealthChecksUI();** is added to the **Startup.cs** file of the **HealthCheck** project.  
![healthCheckStartUp](images/healthCheckStartUp.png)

And appsettings.json file:  
![healthCheckAppsettings](images/healthCheckAppsettings.png)

Use the following URL to access the health check page of all microservices:

> **https://localhost:5100/healthchecks-ui#/healthchecks**

![health_check_collapsed](images/health_check_collapsed.png)

Here, we can see the health status of all microservices. 

If you click on the **Expand All** button, you can see the details of the health check of each microservice.  And you can see additional information like Db connection, or RabbitMq connection.

![health_check_expanded](images/health_check_expanded.png)

If any microservice is unhealthy, we can click on it to see the details of the problem. 
Like you can see in the following image, the **Assessment** microservice is unhealthy because it is not running.

![unhealthy_example](images/unhealthy_example.png)

### References

[Health Monitoring](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/implement-resilient-applications/monitor-app-health)