## Reactive Streams support

### LazyFutureStream provides Reactive Streams Publisher and Subscriber implementations

0.97 of simple-react adds support for the Reactive Streams api. This allows for interoperability between different Reactive Stream implementations (other implementations include Pivotal Reactor, The Reactive Streams reference implementation, Akka Streams, Rx Java and Quasar).

#### Publisher 

LazyFutureStream implements org.reactivestreams.Publisher interface in two ways Asyncrhonously for this release, with a Syncrhonous option coming in simple-react v0.98. With the Asynchronous publisher calls to onNext are made asyncrhonously after request has been called. The Syncrhonous publisher, will by contrast, synchronously call onNext after request has been called.

To subscribe to a LazyFutureStream, simply call the subscribe method on the LazyFutureStream itself.
```java
      LazyFutureStream.react(()->load(1),()->load(2),()->load(3))
                                    .subscribe(subscriber);
```
This publisher implementation publishes results (rather than futures) asynchronously from whatever queue type is backing the LazyFutureStream.

#### Subscriber

To have  a LazyFutureStream subscribe to another Reactive Stream use the FutureStreamSubscriber class.

Simply create a new instance
```java
       FutureStreamSubscriber<Integer> subscriber = new FutureStreamSubscriber<>();
```
pass it to a Publisher
 ```java 
       Publisher publisher;

       publisher.subscribe(subscriber);
```
Then access the LazyFutureStream via the stream method 
```java
      LazyFutureStream<Integer> stream = subscriber.stream();
```
Data will be pulled into the stream when it requests it from the publisher (after a terminal operation - such as forEach as has been invoked).