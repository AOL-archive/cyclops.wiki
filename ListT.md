[cyclops-react : User guide](https://github.com/aol/cyclops-react/wiki)

# ListT

ListT is an [AnyM](https://github.com/aol/cyclops-react/wiki/AnyM) backed implementation of a ListTransformer. That is a type that allows us to manipulate nested Lists directly. 

It is used as a return type for groupedT and slidingT operations on cyclops-react Sequential types (e.g. ReactiveSeq, LazyFutureStream, ListX, SetX, PStackX etc). Like AnyM, ListT has two sub-types ListTValue and ListTTSeq

```java
ReactiveSeq<ListX<Integer>> streamOfLists = ReactiveSeq.of(1,2,3,4,5,6)
                                                       .grouped(2);
//ReactiveSeq[List[1,2],List[3,4],List[5,6]]

streamOfLists.map(list->list.map(i->i*2));

//ReactiveSeq[List[2,4],List[6,8],List[10,12]]

ListT<Integer> nestedLists = ReactiveSeq.of(1,2,3,4,5,6)
                                        .groupedT(2);

//ListT[ReactiveSeq[List[1,2],List[3,4],List[5,6]]]

nestedLists.map(i->i*2);

//ListT[ReactiveSeq[List[2,4],List[6,8],List[10,12]]]

```
## ListTValue

ListTValue represents an List that is nested inside another monad that resolves to a single value (e.g. an Optional / Maybe / Either / Try / Future type).

## ListTSeq

ListTSeq represents an Optional that is nested inside another monad that resolves to a sequence of values (e.g. an Stream or List type).

[ListT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/ListT.html)

### Other monad transformers in Cyclops

* [MaybeT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/MaybeT.html)
* [XorT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/XorT.html)
* [CompletableFutureT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/CompletableFutureT.html)
* [FutureWT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/FutureWT.html)
* [StreamT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/StreamT.html)
* [StreamableT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/StreamableT.html)
* [CompletableFutureT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/CompletableFutureT.html)
* [ListT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/ListT.html)
* [SetT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/SetT.html)
* [TryT](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/monads/transformers/TryT.html)

## Creating an ListT

You can build ListT from static creational methods on ListT such as fromValue or fromIterable

```java
ListTValue<Integer> valueT = ListT.fromValue(Maybe.just(Arrays.asList(10));
ListTSeq<Integer>  seqT = ListT.fromIterable(Arrays.asList(Arrays.asList(),ListX.of(10));
```


## Transforming ListT


### map

transformation operation

```java
valueT.map(i->i*2);

//ListT[Maybe[List[20]]
```

### flatMap

flattening transformation

```java
valueT.flatMap(i->Maybe.just(i*2));

//ListT[Maybe[List[20]]
```

### flatMapT

A flatMap operator where the transforming function returns another monad transformer

```java
valueT.flatMapT(i->MaybeT.fromOptional(Arrays.asList(Maybe.just(i*2)));

//ListT[Maybe[List[20]]
```

## Converting to other types

1. ListT#unwrap will return the wrapped monad, in general this should only be used locally within the same method that the AnyM is created so we can be sure of it's type.
2. ListTValue#toXXXX, ListTSeq#toXXX there are a large range of conversion operators available on the ListTValue and ListTSeq types that can convert ListT's to JDK or cyclops-react monadic types
3. ListT#collect  JDK 8 collectors can be used to convert an ListT from one type to another
4. ListT#to The to method allows both custom operators and custom converters to be used to convert an ListT to another type

## Folding / Reduction

AnyM types also have a full range of fold / reduce operators available, which means that data can often be extracted in useful form **without** conversion back to an unwrapped monadic form.

E.g. to sum all the values in a nested sequence type we can write a generic method like so ->

```java

public AnyM<int> sumValues(ListTSeq<Integer> sequence){
     return sequence.reduce(Monoids.intSum);
}  

```
In this example we will get access to an AnyM which contains the reduced value from all the nested Lists.


## Reactive Streams

AnyM extends Publisher so other reactive Streams implementations can subscribe to our AnyM type.

```java


ReactiveSeq<Integer> stream =  ReactiveSeq.of(1,2,3).map(Arrays::asList);
ListTSeq<Integer> seq = ListT.fromIterable(stream);

Flux<Integer> flux = Flux.from(seq); 

```

## forEach, forEachWithErrors

Similarly we can provide a consumer to listen to each event generated by the wrapped monadic type as we iterate over it.

```java

ListTValue<Integer> value = ListT.fromValue(FutureW.ofResult(Arrays.asList(10)));
ListTSeq<Integer> seq = ListT.fromIterable(ReactiveSeq.of(Arrays.asList(),
                                                                  Arrays.asList(10),
                                                                  Arrays.asList(20),
                                                                  Arrays.asList(30)));

value.forEach(System.out::println);
//10

seq.forEach(System.out::println);
//10
//20
/30
  

```