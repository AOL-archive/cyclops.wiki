# PushableStreamBuilder

PushableStreamBuilder is a builder for building Stream into which data can be pushed. The supported Stream types are

* Standard JDK 8 Stream
* jOOλ Seq
* LazyFutureStream

The PushableStreamBuilder will create a PushableStream type (PushableStream, PushableSeq, PushableLazyFutureStream) (which are an implementations of [jOOλ Tuple2](http://www.jooq.org/products/jOO%CE%BB/javadoc/0.9.5/index.html?org/jooq/lambda/package-summary.html) - they can be defined, accessed and used as such if desired.

## Standard JDK 8 Stream

     PushableStream<Integer> pushable = new PushableStreamBuilder()
              .pushableStream();
     pushable.getInput().add(10);
     pushable.getInput().close();
     assertThat(pushable.getStream().collect(Collectors.toList()),
               hasItem(10));

## jOOλ Seq

    PushableSeq<Integer> pushable = new PushableStreamBuilder()
          .pushableSeq();
    pushable.getInput().add(10);
    pushable.getInput().close();
    assertThat(pushable.getStream().collect(Collectors.toList()),
          hasItem(10));

## LazyFutureStream

    PushableLazyFutureStream<Integer> pushable = new PushableStreamBuilder()
            .pushableLazyFutureStream();
     pushable.getInput().add(100);
    pushable.getInput().close();
    assertThat(pushable.getStream().collect(Collectors.toList()),
          hasItem(100));

## LazyFutureStream from ReactPool

This allows you to pass in an elastic cache LazyFutureStream builders for the LazyFutureStream into the PushableStreamBuilder.

    PushableLazyFutureStream<Integer> pushable = new PushableStreamBuilder()
        .pushable(SequentialElasticPools.lazyReact);
		pushable.getInput().add(100);
		pushable.getInput().close();
		assertThat(pushable.getStream().collect(Collectors.toList()),
				hasItem(100));

## Backpressure

By default the PushableStreamBuilder produces unbounded async datastructures for inputing data into the Stream, but this is configurable.

E.g. 

    new PushableStreamBuilder()
           .withBackPressureAfter(4)
           .withBackPressureOn(true)
           .pushableStream();

This will create a pushable JDK 8 Stream with back pressure after 4 unread messages have been added to the input Queue. Clients will then either be blocked (if using **offer** to add data) or will drop data (if using **add**)

## Writing to multiple Streams

Using an async.Topic as the input datastructure for pushable Streams means that multiple Streams can recieve exactly the same data.

Example 

    MultiplePushableStreamsBuilder<Integer> multi = new PushableStreamBuilder()
           .multiple();
    LazyFutureStream<Integer> pushable = multi
           .pushableLazyFutureStream();
    Seq<Integer> seq = multi.pushableSeq();
    Stream<Integer> stream = multi.pushableStream();


All three Streams (of different types) will recieve exactly the same data when it is pushed

   multi.getInput().offer(100);

Will make 100 available to all three Streams. Note that the Topic will only empty of a value once all three Streams have read it.

## Signals

Any simple-react datastructure can be used with PushableStreamBuilder (and any supported Stream type). Here is an example of building a Java 8 Stream from an async.Signal.

    Signal<Integer> signal = Signal.queueBackedSignal();
    Stream<Integer> pushable = new PushableStreamBuilder()
               .pushableStream(signal.getDiscrete());
    signal.set(100);
    signal.close();
    assertThat(pushable.collect(Collectors.toList()), hasItem(100));

For more information see [understanding the simple-react pull/push model](https://medium.com/@johnmcclean/reactive-programming-with-java-8-and-simple-react-pull-push-model-70751d63628f)