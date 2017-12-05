# LazyFutureStream

LazyFutureStream is a Java 8 Stream with a twist. Each element in the Stream is a Future task that is executed asynchronously, lazily, and potentially in parallel.

## Creating a Stream

A LazyFutureStream behaves similarly to a standard Java 8 Stream on creation. It will not start executing asynchronous tasks until a terminal operation is invoked. There are a number of helpful factory methods. Similarly to Java 8 Stream it can be created via of(T... data).

    Stream.of(1,2,3,4)
    LazyFutureStream.of(1,2,3,4)

## Asynchronous sequential operation

    Stream.of(1,2,3,4).map(it->it+1)
    LazyFutureStream.of(1,2,3,4).map(it->it+1)

Calling collect on the above Streams would result in a Collection containing 2,3,4,5. But the process by which that result was arrived at, would be very different. The LazyFutureStream would execute the non-terminal steps sequentially, but *on a separate thread* (free-thread concurrency). The standard Stream would operate on the current thread. Collect is a JDK 8 Stream method that blocks the current thread. LazyFutureStream can collect on a separate thread using allOf.

## Parallel operation

    Stream.of(1,2,3,4).parallel().map(it->it+1).collect(Collector.toList())
    LazyFutureStream.parallel(1,2,3,4).map(it->it+1).collect(Collector.toList())

The operation between these two Streams is also different. The JDK parallel Stream operates by generating [substreams that are processed in parallel](http://docs.oracle.com/javase/tutorial/collections/streams/parallelism.html)
> When a stream executes in parallel, the Java runtime partitions the stream into multiple substreams. Aggregate operations iterate over and process these substreams in parallel and then combine the results.

LazyFutureStream operates by executing each individual operation independently and responding asynchronously to a callback when it completes. This allows us to capture and respond to the state of each task when it completes. Then we can catch and recover from errors, for example. We can retry, if the call fails.  We could also change the concurrency rules for each stage in the LazyFutureStream. We can also send in multiple map requests to the same stage, forking the Stream in multiple directions.

## Infinite processing

LazyFutureStreams can be very large, potentially infinite in fact. LazyFutureStream provides some functions that help manage that fact.

### run

Run allows the triggering terminal operation of a LazyFutureStream to run on a separate thread. This means the LazyFutureStream can be configured so as to run constantly while the current thread remains unblocked.

       LazyFutureStream.generate( () -> readNextRecord())
                       .map(record -> process(record))
                       .consume(record -> save(record))
                       .run()

### Limiting infinite streams

As of SimpleReact v0.4 some care needs to be taken when using #limit# with #infinite# LazyFutureStreams. Some LazyFutureStream methods are implemented by populating an asynchronous queue and then reading data sequentially in a different stream from there. If the desired effect is constant processing of Streaming data, this should have no impact.

But where users only want to process some portion of the LazyFutureStream, by applying a limit, that limit needs to be applied in the Stream before (rather than after) affected operations such as flatMap. With the exception of flatMap and merge which return LazyFutureStream, all impacted operations return Seq instead of LazyFutureStream. We intend to add auto-closing for infinite producers when such methods are called in the future, but for now, if you wish to apply a limit to a LazyFutureStream, please do so before calling a function with return type Seq (or flatMap / merge).


## All of the Stream methods are available

e.g.

       LazyFutureStream.of(1,2,3,4)
                      .filter(it -> it<3)
                      .map(num -> num*100)
                      .reduce(0,(acc,next)-> acc+next)


## Along with Extra functionality

All of the SimpleReactStream API methods.
All of the jOOλ Seq methods.
  
    LazyFutureStream.parallel(1,2,3,4)
                     .retry(id-> loadFromCache(id))
                     .onFail(id-> loadFromDb(id))
                     .capture(id -> logFailure(id))
                     .concat(batchedStreams.flatMap(it -> it.stream())
                     .allOf(Collection<Data> data -> data.stream()
                                                         .reduce(new Aggregate(), (acc,next) -> 
                                                                 acc.appendData(next))    
                      ).consume(aggregateData -> addToQueue(aggregateData))

To split a LazyFutureStream
     
     LazyFutureStream<Integer> stream = LazyFutureStream.of(1,2,3,4)
                                                .map(it->it*1000000);
     List<String> toStrings = stream.map(it-> it+"!")
                                    .block();
     List<Date> toDates = stream.map(Date::new)
                                .block();

Another example

      LazyFutureStream<Data> dataStream = lazyReact.fromStreamNoCompletableFutures(
                                                data.stream())
                                                .map(it -> cleanUserData(it));

      dataStream.retry(data -> confirmSaved(data))
                               .onFail(e-> writeToFailover(e.getValue()))
                               .capture(e -> logFailure(e.getValue()) ; 
                               // <-- ensure data saved on separate thread

      List<SavedData> response = dataStream.map(data -> confirmSaved(data))
                                .block(); //<-- responsive save attempt

### Asynchronous core operations and Synchronous support operations

Some methods in LazyFutureStream operate both synchronously and asynchronously. For example *merge* synchronously merges two streams. But.. it operates synchronously on an immediately available Stream of CompletableFutures. The results of those futures, the actual results of the merge, are populated asynchronously.

Operations will operate as asynchronously as possible with LazyFutureStreams. For example reduce operations will start processing as soon as the first future results start flowing into that phase, but meanwhile, Futures from much earlier phases may still be waiting to be populated while processing or I/O operations continue on a separate thread.

## Visualising LazyFutureStream Operations

The LazyFutureStream flow is triggered by a terminal operation, and can be managed & performance optimised via configuration options and the 'run' method.


**limit** - limits computations started.
When a limit is applied to a LazyFutureStream it is applied to the tasks before they start. For versions before the planned SimpleReact v0.5, specifying a limit early in a LazyFutureStream that you don’t want to run constantly is recommended. v0.5 will include the ability for consuming threads to auto-close producing threads and reduce the need for programmatic management of LazyFutureStreams by users.

![lazyfuturestream limit](https://cloud.githubusercontent.com/assets/9964792/6320738/04cd3678-bade-11e4-9268-b224b6c2dd21.png)
**skip** - For LazyFutureStream specifying a skip will skip the first X tasks specified in the previous stage.

![lazyfuturestream - skip](https://cloud.githubusercontent.com/assets/9964792/6329113/7291ff54-bb65-11e4-8d40-024e731a588e.png)
**map/then**
converts input data in one format to output data in another.

![stream map/then](https://cloud.githubusercontent.com/assets/9964792/6320750/3e6ccaa6-bade-11e4-9ebf-ad63996c489f.png)
**retry** allows stages in a stream to be replayed for individual tasks.

![stream retry](https://cloud.githubusercontent.com/assets/9964792/6320754/4ea4061e-bade-11e4-8692-481e0dc0e3f9.png)
**onFail** allows default values, or alternative computations to be used on failure.

![stream onFail](https://cloud.githubusercontent.com/assets/9964792/6320747/34c8d666-bade-11e4-817d-2d4c5c3fa6e7.png)
**capture** allows logging and similar failure capture to occur.

![eagerfuturestream capture](https://cloud.githubusercontent.com/assets/9964792/6329474/8ee5cdea-bb68-11e4-96c3-d8335879408e.png)
**allOf** allows result collection to occur asynchronously, leaving the calling thread unblocked.

![stream allOf](https://cloud.githubusercontent.com/assets/9964792/6320739/0a98c8ba-bade-11e4-9097-0b3209a5aba1.png)
**flatMap** splits a single result into multiple tasks by returning a Stream from the flatMap method.

![stream flatMap](https://cloud.githubusercontent.com/assets/9964792/6320742/18ce599a-bade-11e4-8bdb-8909c71da06c.png)

**zip** merges two streams by taking the next available result from each stream. For sequential streams, this will be determined by start order - for parallel streams, order is non-deterministic

![stream zip](https://cloud.githubusercontent.com/assets/9964792/6320745/2a52717e-bade-11e4-93c7-8965a2d6f3ab.png)

**toQueue** creates a new simplereact.aysnc.Queue that is populated asynchronously by the current Stream. Another Stream (Consumer) can be created from the Queue by calling queue.toStream()
![eagerfuturestream toqueue](https://cloud.githubusercontent.com/assets/9964792/6329104/5eb15034-bb65-11e4-9f18-82c34065465f.png)