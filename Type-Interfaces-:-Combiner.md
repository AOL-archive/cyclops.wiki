# The Combiner interface

A [Combiner](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/applicative/Combiner.html) can be used to combine values inside wrapped types by applying a function. It is a lighter weight super-class of ApplicativeFunctor.

In cyclops-react it has the following methods

* combine : *lazily* combines the current ApplicativeFunctor with another Value or Combiner/ ApplicativeFunctor type via a user supplied function

## Examples

```java
FutureW.ofSupplier(this::loadData,exec)
       .combine(Maybe.just(10),(a,b)->a+b))//asynchronously apply the adding function when loadData completes

```

## Implementations


AnyMValue<T>, ApplicativeFunctor<T>, Eval<T>, FeatureToggle<F>, Ior<ST,PT>, Maybe<T>, TransformerValue<T>, Try<T,X>, Xor<ST,PT>
