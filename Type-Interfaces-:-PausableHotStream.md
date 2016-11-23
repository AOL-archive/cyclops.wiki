# The PausableHotStream interface

The [PausableHotStream](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/stream/PausableHotStream.html) interface represents a [HotStream](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-HotStream) that is pausable.

PausableHotStream contains the following methods

* pause - pause this HotStream
* unpause - unpause this HotStream
	

## Example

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

