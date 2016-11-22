# The Filterable interface

A [Filterable](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/Filterable.html) represents a type that can be filtered (e.g. filtering a Maybe#some to get a Maybe#none if the predicate doesn't hold, or removing elements from a List).

In cyclops-react it has the following methods

* filter : keep a value if the predicate holds otherwise filter it out
* filterNot : keep a value/s if the predicate doesn't hold otherwise filter it out
* notNull : keep a value if it is not null
* ofType : keep a value if it is of a particular type

## Example

```java

ListX.of(1,2,3,null,4)
     .notNull();
//ListX[1,2,3,4]

```

## Implementations

AnyMSeq<T>, AnyMValue<T>, CollectionX<T>, CompletableFutureT<A>, DequeX<T>, Eval<T>, EvalT<T>, FeatureToggle<F>, FilterableFunctor<T>, FluentCollectionX<T>, FluentSequenceX<T>, FoldableTransformerSeq<T>, FutureWT<A>, Ior<ST,PT>, IterableFilterable<T>, JoolManipulation<T>, LazyFutureStream<U>, ListT<T>, ListX<T>, MapX<K,V>, Maybe<T>, MaybeT<T>, MutableCollectionX<T>, MutableSequenceX<T>, OptionalT<T>, PBagX<T>, PersistentCollectionX<T>, PMapX<K,V>, POrderedSetX<T>, PQueueX<T>, PSetX<T>, PStackX<T>, PVectorX<T>, QueueX<T>, ReactiveSeq<T>, SetT<T>, SetX<T>, SortedSetX<T>, Streamable<T>, StreamableT<T>, StreamT<T>, TransformerValue<T>, Try<T,X>, TryT<T,X>, WrappingFilterable<T>, Xor<ST,PT>, XorT<ST,T>