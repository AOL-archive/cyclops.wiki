#simple-react and Reactive Streams

As of v0.97 simple-react now implements the Reactive Stream spec providing both a Publisher and Subscriber, thus aiding interoperability with other Reactive Stream implementations.

SimpleReact's focus is on providing simple concurrency based on the Java 8 Streams and the CompletableFuture API's. As such there are no plans to implement the Reactive Streams spec in SimpleReact. 


> The main goal of Reactive Streams is to govern the exchange of stream data across an asynchronous boundary – think passing elements on to another thread or thread-pool — while ensuring that the receiving side is not forced to buffer arbitrary amounts of data. In other words, backpressure is an integral part of this model in order to allow the queues which mediate between threads to be bounded. The benefits of asynchronous processing would be negated if the communication of backpressure were synchronous (see also the Reactive Manifesto), therefore care has been taken to mandate fully non-blocking and asynchronous behavior of all aspects of a Reactive Streams implementation. 

##CompletableFuture

SimpleReact uses a Stream of CompletableFutures. The completion of a stage for one CompletableFuture triggers the asynchronous execution of the next the stage. Within a Stream producing stages can not get ahead of consuming stages. 

e.g.
    
     AtomicInteger next = new AtomicInteger(0);
      SimpleReact.lazy().reactInfinitely(() -> next.incrementAndGet())
		.peek(it -> System.out.println("*"+ Thread.currentThread().getId()))
		.peek(it -> System.out.println(it))
		.then(it -> sleep(it)).run();

This will run infinitely, without running out of memory. The main challenge for SimpleReact is to prevent more internal chains of CompletableFutures being created than is healthy for the JVM it is operating on. SimpleReact does this via the LimitingMonitor Wait Strategy that keeps the number of active chains of CompletableFuture within a configurable range [Fine Tuning SimpleReact](https://github.com/aol/simple-react/wiki/Fine-tuning-SimpleReact).

With 4 threads the changes in utilisation look like this:

* 4 number generating processes
* 4 waiting heavy processing processes

***

* 3 number generating processes
* 3 waiting heavy processing processes
* 1 active heavy processing processes

***

* 3 number generating processes
* 2 waiting heavy processing processes
* 2 active heavy processing processes

***

* 3 number generating processes
* 1 waiting heavy processing processes
* 3 active heavy processing processes

***

* 0 number generating processes
* 0 waiting heavy processing processes
* 4 active heavy processing processes

***

* 1 number generating processes
* 1 waiting heavy processing processes
* 3 active heavy processing processes

***

* 2 number generating processes
* 2 waiting heavy processing processes
* 2 active heavy processing processes

And so on, in a cycle.

Where a separate producing Stream populates an external data structure, that is read by a consuming Stream, it is possible that producers outperforming consumers could generate very large amounts of data. In SimpleReact this can be mediated by a SimpleReact Queue, Topic or Signal backed by a Java BlockingQueue implementation (LazyFutureStream uses a non-blocking queue).

## Java 8 Streams

Java 8 provides a rich Streaming API, which already has many community enhancements such as [jOOλ](https://github.com/jOOQ/jOOL) and [LazySeq](https://github.com/nurkiewicz/LazySeq) with it's own in-built parallel facility that SimpleReact can integrate with.

## Joining Streams

Since v0.2 SimpleReact has had Stream plumbing infrastructure such as Queues, Topics and Signals that can be used to apply backpressure to fast producing streams. Since v0.3 SimpleReact implements the jOOλ Seq interface, that provides Stream merging methods such as Zip. SimpleReact can use it's own Queue implementation to apply backpressure to the fast producing Stream in a Zip (or similar Stream joining) operation.

## Similarities with Reactive Streams

> In summary, Reactive Streams is a standard and specification for Stream-oriented libraries for the JVM that
> process a potentially unbounded number of elements
> in sequence,
> asynchronously passing elements between components,
> with mandatory non-blocking backpressure.

SimpleReact supports processing an unlimited number of elements, in sequence, asynchronously passing elements between components, with non-blocking backpressure.