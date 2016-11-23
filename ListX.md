# ListX

[ListX](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/data/collections/extensions/standard/ListX.html) is an extended JDK List. 

It implements [List]( ), [ConvertableSequence]( ), [CyclopsCollectable]( ), [ExtendedTraversable]( ), [Filterable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Filterable), [Foldable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Foldable), [Functor](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Functor), java.lang.Iterable<T>, [IterableFilterable]( ), [IterableFoldable]( ), [IterableFunctor] ( ),  OnEmpty<T>, OnEmptySwitch<T,java.util.List<T>>, org.reactivestreams.Publisher<T>, [Sequential]( ), [To](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-To), [TransformerTraversable](), [Traversable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Traversable), [Unit](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Unit), [Zippable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Zippable), [ZippingApplicativable]( )

## Extensions methods

## Eager v Lazy exeuction

LazyListX in cyclops-reactor offers lazy execution of extension operators.

## Mutability

By default ListX instances are backed by a mutable ArrayList. This is configurable via the fromIterable method e.g.

ListX.fromIterable(ListX.immutableCollector(), Arrays.asList(1,2,3,4))
		      .plus(5);

For a persistent alternative see [PVectorX](PVectorX) or [PStackX](PStackX).