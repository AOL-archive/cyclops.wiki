If a stage in a reactive flow is significantly slower than other stages, it can cause a backlog of unexecuted tasks to build within the Simple React task executor. If a single task executor is being used, this can impact the delivery of both downstream and upstream tasks. Worse if I/O blocking is involved it can cause serious under utilisation of available processing power.

## Separating Task Executors

This can be alleviated by moving the slow stage onto a separate task executor, and this can be achieved by passing stage handler to a new SimpleReact instance e.g. 

    
      new SimpleReact(fastStageTaskExecutor)
                    .react( () -> 1, () ->2)
                    .then( input -> input*100)
                    .withTaskExecutor(slowStageTaskExecutor)
                    .then(input -> writeToDb(input))
                    .withTaskExecutor(fastStageTaskExecutor)
                    .then(input -> respond(input))
            
## Throttling

In so doing we may well speed up the execution of the tasks executed by the fastStageTaskExecutor. This in turn may result in more tasks being supplied to the slowStageTaskExecutor. If your task executors are using unbounded queues, you may experience memory usage problems where tasks result in larger objects being created. Alternatively with  bounded queues you may reach their limits. There are currently no API methods in Simple React for throttling downstream tasks - but the JDK task execution api does provide a number of options - filtering can be used to reduce the flow of information in a lossy way (by implementing a take / skip / sample Predicate). This will be included in the v0.11 release. Rate limiting can be implemented by a Consumer that tracks throughput and introduces pauses if throughput is too high - if the slow and fast stages are kept on separate task executors, it can be used to maintain a balance (built in Consumers in v0.11). 

* Reduce the number of resources (threads) available to the fast stage. Providing the stage running too quickly with less system resources, should slow down the rate of event production by that stage. This comes at a cost though. 
It may involve introducing another task executor (in our example resulting in fastStageTaskExecutor, slowStageTaskExecutor and throttledStageTaskExecutor), with more total threads & context switching.

* Using an unbounded queue work can be pushed back onto the calling task executor using a RejectedExecutionHandler of ThreadPoolExecutor.CallerRunsPolicy. When the max queue size of the slowTaskExecutor is reached, any additional tasks will be queued on the fastTaskExecutor, until production and consumption return to some form of balance.


           