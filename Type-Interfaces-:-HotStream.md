# The HotStream interface

The [HotStream](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/stream/HotStream.html) interface represents a Stream that is actively emitting values.

HotStream contains the following methods

* connect() : this will open a connection backed by a OneToOneConcurrentArrayQueue with a max of 256 elements. 
* connect(java.util.Queue) : this allows users to create a connection backed by their Queue of choice
* connectTo(java.util.Queue<T> queue, java.util.function.Function<ReactiveSeq<T>,R> to) : Allows users to connect to the HotStream converting the connected ReactiveSeq to their Stream of choice.
	

## Example

```java
 ReactiveSeq.range(1,1_000_000_000)
            .hotStream(exec)
            .connect()
            .forEach(System.out::println)
```


## Used in

ReactiveSeq<T>, LazyFutureStream<T>

## Subtypes

PausableHotStream<T>, NonPausabelHotStream<T>

