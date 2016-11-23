

# What is simple-react

simple-react is a set of 3 Streams / Stream-like structures for different Java 8 use cases. They are 

1. [SimpleReactStream](http://static.javadoc.io/com.aol.simplereact/simple-react/0.99.3/com/aol/simple/react/stream/traits/SimpleReactStream.html)
2. [LazyFutureStream](http://static.javadoc.io/com.aol.simplereact/simple-react/0.99.3/com/aol/simple/react/stream/traits/LazyFutureStream.html)
3. [ReactiveSeq](http://static.javadoc.io/com.aol.cyclops/cyclops-sequence-api/6.0.2/com/aol/cyclops/sequence/ReactiveSeq.html) 


## LazyFutureStream 
Provides a more advanced Stream-api over a custom Fast Future implementation. Particularly suited for advanced operations on data captured / retrieved via blocking I/O. Tasks that can be executed independently of each data element are handled by the Futures as per SimpleReact. Streaming tasks (such as windowing) that require access to a sequential Stream of data push results from each Future Task to a wait-free queue, from which data can be sequentially Streamed before being distributed across threads to the next set of FastFuture tasks.

LazyFutureStream implements the reactive-streams api can be either a reactive-streams publisher or subscriber.

LazyFutureStream extends ReactiveSeq which in turn extends [jOOλ Seq](http://www.jooq.org/products/jOO%CE%BB/javadoc/0.9.7/org/jooq/lambda/Seq.html) which in turn extends java.util.stream.Stream

## ReactiveSeq
Provides the same advanced Stream-api but implemented as a pure, fast, single-threaded Stream that is suitable for typical CPU bound Stream operations. ReactiveSeq Streams can be executed on the current thread or asynchronously on a targeted alternative thread.

# Stream type overview

| FEATURE                                          | SimpleReact         | ReactiveSeq           | LazyFutureStream    | JDK 8 Stream (sequential) | JDK 8 Stream (parallel) |
|--------------------------------------------------|---------------------|---------------------|---------------------|---------------------------|-------------------------| 
| Multithreading                                   | Yes                 | No                  | Yes                 | No                        | Yes                      | 
| Optimized for multithreaded blocking I/O         | Yes                 | No                  | Yes                 | No                        | No                      |
| Optimized for CPU bound operations               | No                  | Yes                 | No                  | Yes                       | Yes                     | 
| Eager / Lazy                                     | Eager               | Lazy                | Lazy                | Lazy                      | Lazy                    | 
| Free-threading (target single thread not current)| Yes                 | Yes                 | Yes                 | No                        | No (except 'hack')      | 
| Target different executors per stage             | Yes                 | No                  | Yes                 | No                        | No                      | 
| Concurrency configurability                      | Highly configurable | Yes                 | Highly configurable | No                        | Limited                 | 
| Failure recovery                                 | Yes                 | Yes                 | Yes                 | No                        | No                      | 
| Retry support                                    | Yes                 | Yes                 | Yes                 | No                        | No                      | 
| Time control                                     | No                  | Yes                 | Yes                 | No                        | No                      | 
| Batching  / windowing                        	   | No                  | Yes                 | Yes                 | No                        | No                      |
| Zipping                                     	   | Yes                 | Yes                 | Yes                 | No                        | No                      |
| Compatible with SimpleReact async datastructures | Yes                 | Yes                 | Yes                 | No                      	 | No                      | 
| each task can be executed independently          | Yes                 | No                  | Yes                 | No                        | No                      | 
| async terminal operations                        | No                  | Yes                 | Yes                 | No                        | No                      | 
| implements java.util.stream.Stream               | No                  | Yes                 | Yes                 | Yes                       | Yes                     | 
| reactive-streams support in simple-react         | Yes                 | Yes                 | Yes                 | Yes                       | Yes                     | 
| HotStreams support in simple-react               | No                  | Yes                 | Yes                 | Yes                       | Yes                     | 

 

simple-react is a [fast](https://github.com/aol/simple-react/wiki/Benchmark-for-SimpleReact) Reactive Streams ([http://www.reactive-streams.org/](http://www.reactive-streams.org/)) implementation that also implements, and significantly enhances, the [JDK 8 Stream](https://github.com/aol/simple-react/wiki/JDK-8-Reactive-Streams) interface, to provide [powerful asynchronous Streams](https://github.com/aol/simple-react/wiki/A-simple-API,-and-a-Rich-API) backed by your choice of [wait-free queues](https://github.com/aol/simple-react/wiki/Agrona-Wait-Free-Queues) (with or without mechanical sympathy) or blocking queues. simple-react reuses standard Java 8 functional interfaces and libraries such as CompletableFuture.

LazyFutureStream pulls 'chains' of asynchronous FastFuture tasks into existance (SimpleReact pull 'chains' of CompletableFutures into existence).

![screen shot 2015-07-02 at 9 43 51 pm](https://cloud.githubusercontent.com/assets/9964792/8487360/8565cd32-2103-11e5-8253-26813dae66f5.png)


##Stream Types

![latest simplereactstreaming types](https://cloud.githubusercontent.com/assets/9964792/10453001/d7a6b3a2-71a0-11e5-9c05-3b91d69d5a34.png)
 
## Asynchronous datastructures

* Queue : async queue that can be used to join producing and consuming streams. Multiple consuming streams (if connected) compete for messages on the queue.

* Topic : async topic that can be used to join producing and consuming streams. Multiple consuming streams (if connected) recieve each message on the topic.

* Signal : async signal that can stream changes, backed by either a Topic or a Queue.

![simplereact datastructures](https://cloud.githubusercontent.com/assets/9964792/6320736/fb884daa-badd-11e4-801f-9a61a5213be2.png)
 


SimpleReact is a parallel Stream library that implements java.util.stream.Stream. Under the hood, SimpleReact manages parallel streams as a stream of CompletableFutures. SimpleReact provides a simple core API based on the Promises / A++ spec, while also providing a full rich range of options by implementing both JDK 8 Stream, and the scala-like [jOOλ Seq](http://www.jooq.org/products/jOO%CE%BB/javadoc/0.9.7/org/jooq/lambda/Seq.html). SimpleReact goes beyond the traditional Java 8 Streaming interface by offering failure recovery, capture and retry functionality.

It is an easy to use, concurrent, reactive programming library for JDK 8.  It provides a focused, simple and limited core Reactive API aimed at solving the 90% use case - but without adding complexity. It is a core goal of SimpleReact to integrate with JDK 8 Stream libraries for maximum reuse and plugability.

See [A Simple Api, and a Rich Api](https://github.com/aol/simple-react/wiki/A-simple-API,-and-a-Rich-API) for details on SimpleReact core and the java Streaming interfaces.

## Getting SimpleReact


* [Adding SimpleReact as a dependency](https://github.com/aol/cyclops-react/wiki/Adding-SimpleReact-as-a-dependency)
* [Search Maven](http://search.maven.org/#search%7Cga%7C1%7Ccom.aol.simplereact)


##Documentation

* [Reactive programming with Java 8 and simple-react: The Tutorial](https://medium.com/@johnmcclean/reactive-programming-with-java-8-and-simple-react-the-tutorial-3634f512eeb1)
* [wiki](https://github.com/aol/simple-react/wiki)
* [Javadoc](http://www.javadoc.io/doc/com.aol.simplereact/simple-react/0.99.3)
* [Articles on medium](https://medium.com/search?q=simplereact)




##Getting started

* [See an illustrative getting started example](https://github.com/aol/simple-react/wiki/Getting-started-with-a-simple-example)

* [What does Simple React do](https://github.com/aol/simple-react/wiki/What-does-SimpleReact-do%3F)

* [Understanding simple-react pull/push model](https://medium.com/@johnmcclean/reactive-programming-with-java-8-and-simple-react-pull-push-model-70751d63628f)



## Why SimpleReact

Why daisy-chain together CompletableFuture's by hand? SimpleReact allows you to put together sophisticated concurrent chains of CompletableFutures with a very easy to use API.

SimpleReact is built on top of JDK standard libraries and unlike other Reactive implementations for Java, specifically targets JDK 8 and thus reuses rather than reinvents  Streams, Functional interfaces etc. SimpleReact augments the *parallel* Streams functionality in JDK by providing a facade over both the Streams and CompletableFuture apis. Under-the-hood, SimpleReact *is* a Stream of CompletableFutures, and presents that externally as an api somewhat inspired by the Javascript Promises / A+ Spec (https://promisesaplus.com/).

Everything is concurrent in SimpleReact. While this does limit some of the syntax-sugar we can provide directly, the small & focused SimpleReact Api together with the Apis of the underlying JDK 8 primitives offer often surprising levels of power and flexibility.

* [See an example of using CompletableFuture directly with SimpleReact](https://github.com/aol/simple-react/wiki/Example-:-Reacting-to-Asynchronous-Events-with-a-Stream-of-CompletableFutures)

#SimpleReact Streams and commands

* [List of operators] (https://github.com/aol/simple-react/wiki/A-simple-API,-and-a-Rich-API)
* [Batching, control, sharding and zipping operators ](https://github.com/aol/simple-react/wiki/Batching,-Time-Control,-Sharding-and-Zipping-Operators)

##limit



###LazyFutureStream, SimpleReactStream, ReactiveSeq

When a limit is applied to  a LazyFutureStream it is applied to the tasks before they start. 

![lazyfuturestream limit](https://cloud.githubusercontent.com/assets/9964792/6320738/04cd3678-bade-11e4-9268-b224b6c2dd21.png)




##skip

Skip will perform as in the same way as Limit for all three Stream types but skips the first X data points instead.


###LazyFutureStream
For LazyFutureStream specifying a skip will skip the first X tasks specified in the previous stage.

![lazyfuturestream - skip](https://cloud.githubusercontent.com/assets/9964792/6329113/7291ff54-bb65-11e4-8d40-024e731a588e.png)


##map / then

###EagerFutureStream, LazyFutureStream, SimpleReactStream

For all three Streams map or then converts input data in one format to output data in another.

![stream map/then](https://cloud.githubusercontent.com/assets/9964792/6320750/3e6ccaa6-bade-11e4-9ebf-ad63996c489f.png)

##retry

###EagerFutureStream, LazyFutureStream, SimpleReactStream

Retry allows a task in a stage to be retried if it fails

![stream retry](https://cloud.githubusercontent.com/assets/9964792/6320754/4ea4061e-bade-11e4-8692-481e0dc0e3f9.png)

##onFail

###LazyFutureStream, SimpleReactStream
For all three Streams onFail allows recovery from a Streaming stage that fails.

![stream onFail](https://cloud.githubusercontent.com/assets/9964792/6320747/34c8d666-bade-11e4-817d-2d4c5c3fa6e7.png)

##capture

### LazyFutureStream, SimpleReactStream

Capture allows error handling for unrecoverable errors.

![eagerfuturestream capture](https://cloud.githubusercontent.com/assets/9964792/6329474/8ee5cdea-bb68-11e4-96c3-d8335879408e.png)

##flatMap

###EagerFutureStream, LazyFutureStream, SimpleReactStream

For all three Streams specifying a flatMap splits a single result into multiple tasks by returning a Stream from the flatMap method.

![stream flatMap](https://cloud.githubusercontent.com/assets/9964792/6320742/18ce599a-bade-11e4-8bdb-8909c71da06c.png)

##allOf (async collect)
###SimpleReactStream

allOf is the inverse of flatMap. It rolls up a Stream from a previous stage, asynchronously into a single collection for further processing as a group.

![stream allOf](https://cloud.githubusercontent.com/assets/9964792/6320739/0a98c8ba-bade-11e4-9097-0b3209a5aba1.png)

##anyOf
###SimpleReactStream

anyOf progresses the flow with the first result received.

![eagerfuturestream anyof](https://cloud.githubusercontent.com/assets/9964792/6586388/01c07982-c771-11e4-90fc-9fae9ec17aba.png)


##block / collect
###ReactiveSeq, LazyFutureStream, SimpleReactStream

Block behaves like allOf except that it blocks the calling thread until the Stream has been processed.

![eagerfuturestream block](https://cloud.githubusercontent.com/assets/9964792/6329382/9d475a76-bb67-11e4-9fe9-b081046a659b.png)

##zip
###ReactiveSeq, LazyFutureStream, SimpleReactStream

Zip merges two streams by taking the next available result from each stream. For SimpleReactStreams the underlying Stream of futures is zipped, connnecting two future objects into a Tuple2.

![stream zip](https://cloud.githubusercontent.com/assets/9964792/6320745/2a52717e-bade-11e4-93c7-8965a2d6f3ab.png)


##toQueue
###LazyFutureStream, SimpleReactStream

toQueue creates a new simplereact.aysnc.Queue that is populated asynchronously by the current Stream. Another Stream (Consumer) can be created from the Queue by calling queue.toStream()
![eagerfuturestream toqueue](https://cloud.githubusercontent.com/assets/9964792/6329104/5eb15034-bb65-11e4-9f18-82c34065465f.png)

#Choosing A Stream Type

The key components in choosing what type of Stream to create are :

1. Eager or Lazy
2. Multi-threaded blocking I/O or CPU bound tasks
4. What data a stream should be provided with
5. Optimising Stream performance

##Eager Streams and Lazy Streams

SimpleReactStreams can be either Eager or Lazy, by default they are Eager.

Eager Streams start processing immediately, while Lazy Streams start processing when a terminal operation is invoked.

SimpleReact provides builder classes, and JDK 8 Stream style factory methods on the Stream itself that can be used to create appropriate Streams.

*SimpleReact - builder class for SimpleReact

*LazyReact - builder class for LazyFutureStreams

    
