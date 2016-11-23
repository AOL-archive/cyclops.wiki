# The Unit interface

The [Unit](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/Unit.html) interface defines a unit method that allows us to create new instances of the implementing type (with a configurable generic type).

Unit contains a single method

* unit : create a new instance of the concrete type of the Unit with the supplied generic parameter


## Examples

```java
ListX<String> list = ListX.of(1,2,3)
                           .unit("hello");
```

This can be very useful for AnyM based types (AnyM, AnyMSeq, AnyMValue & Monad Transformers) as it allows us to create an instance of the underlying type without even knowing what it is.

E.g. with a Javaslang Either

```java
AnyMSeq<String> list = Javaslang.value(Either.left(1))
                                .unit("hello");   //Either.right("hello");
```
## Implementations

AnyM<T>, AnyMSeq<T>, AnyMValue<T>, CompletableFutureT<A>, DequeX<T>, EmptyUnit<T>, Eval<T>, FeatureToggle<F>, FluentCollectionX<T>, FluentSequenceX<T>, FutureWT<A>, Ior<ST,PT>, LazyFutureStream<U>, ListX<T>, Maybe<T>,  PBagX<T>, PersistentCollectionX<T>, POrderedSetX<T>, PQueueX<T>, PSetX<T>, PStackX<T>, PVectorX<T>, QueueX<T>, ReactiveSeq<T>, SetX<T>, SortedSetX<T>, Streamable<T>, TransformerValue<T>, Try<T,X>, Xor<ST,PT>
