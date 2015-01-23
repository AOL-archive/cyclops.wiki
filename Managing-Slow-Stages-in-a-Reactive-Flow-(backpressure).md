If a stage in a reactive flow is significantly slower than other stages, it can cause a backlog of unexecuted tasks to build within the Simple React task executor. If a single task executor is being used, this can impact the delivery of both downstream and upstream tasks. Worse if I/O blocking is involved it can cause serious under utilisation of available processing power.

The can be alleviated by moving the slow stage onto a separate task executor, and this can be achieved by passing stage handler to a new SimpleReact instance e.g. 

    
      new SimpleReact(fastStageTaskExecutor)
                    .react( () -> 1, () ->2)
                    .then( input -> input*100)
                    .withTaskExecutor(slowStageTaskExecutor)
                    .then(input -> writeToDb(input))
                    .withTaskExecutor(fastStageTaskExecutor)
                    .then(input -> respond(input))
              
           