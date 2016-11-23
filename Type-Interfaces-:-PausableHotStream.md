# The PausableHotStream interface

The [PausableHotStream](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/stream/PausableHotStream.html) interface represents a Stream that is actively emitting values that can be paused it is a subclass of [HotStream](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/stream/HotStream.html).

PausableHotStream adds the following methods

* pause - pauses emission from the HotStream. 
* unpause - unpauses emission from the HotStream
	

## Examples

### One

```java
     PausableHotStream<Integer> s = ReactiveSeq.range(0,Integer.MAX_VALUE)
                                               .limitWhile(i->active)
                                               .peek(this::pauseFor1Second)
                                               .pausableHotStream(exec1);
       Integer oldValue = value.get();
       s.connect()
        .limit(10000)
        .futureOperations(exec2)
        .forEach(System.out::println);
        
        for(int i=0;i<5;i++){
               s.pause();
               Thread.sleep(3_000);
               s.unpause();
               Thread.sleep(3_000);
         } 

       
```

### Two

```java
PausableHotStream<Integer> s = ReactiveSeq.range(0,Integer.MAX_VALUE)
				          .primedPausableHotStream(exec);

s.connect()
 .forEachX(5,System.out::println);

s.pause();

s.connect()
 .forEachX(5000,System.out::println);

//different thread

s.unpause();
```



## Used in

ReactiveSeq<T>, LazyFutureStream<T>

## Accessed via

```java
ReactiveSeq#pausableHotStream
LazyFutureStream#pausableHotStream
ReactiveSeq#primedHotStream
LazyFutureStream#primedHotStream
```