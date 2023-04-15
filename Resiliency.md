## Resiliency and Fault Tolerance with Polly

Resiliency and fault tolerance are important concepts in microservices architecture. Services are distributed among   
several nodes and interact with one another through a network in a microservices architecture.   
This implies that failures could happen anywhere in the system, which could have an effect on the reliability and   
availability of the entire system.

A system's resilience is its capacity to tolerate failures and recover from failures. On the other side, the ability of   
a system to function even in the face of errors is referred to as fault tolerance. Circuit breakers, retries, and timeouts   
are a few of the strategies that can be used to create fault tolerance. 

In SuuCat we have implemented resiliency and fault tolerance using **Polly**. Polly is a .NET library that provides   
a number of policies that can be used to implement resiliency and fault tolerance in a microservices architecture.  

The following code calls the **MigrateDatabaseAndSeed()** method to create the database and seed it with data.

![polly_programCs](images/polly_programCs.png)    

**MigrateDatabaseAndSeed()** method uses the Polly library to implement a retry policy for a database seeding operation.  
The **Handle** method  of the Policy class, which describes the kind of exception to be handled, is used to first build a   
retry policy. In this instance, the policy is configured to handle any exceptions thrown while seeding the database.

![polly_MigrateDatabaseAndSeed](images/polly_MigrateDatabaseAndSeed.png)    

The policy is then set up to use the WaitAndRetry method to retry the action up to five times. The amount of time to wait   
between retries is specified using the sleepDurationProvider option. The Math.Pow function is used to calculate 2 raised   
to the power of the retry attempt number in order to get the duration in this situation. As a result, the first retry will   
wait for 2 seconds, the second for 4 seconds, the third for 8 seconds, and so on.

![polly_docker_log1](images/polly_docker_log1.png)    

![polly_docker_log2](images/polly_docker_log2.png)    

As you can see in the above Docker logs, the database seeding operation is retried 3 times before it succeeds. The first retry   
is done after 2 seconds, the second retry is done after 4 seconds, and the third retry is done after 8 seconds. The database   
seeding operation will be retried 3 times before it succeeds. This can be tested by stopping the PostgreSQL AssessmentDB   
container on Docker and then starting it again, while starting the Assessment API. 

### References

[Polly Github](https://github.com/App-vNext/Polly)
