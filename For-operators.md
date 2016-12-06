# forEach operators

cyclops-react types ([Eval](Eval), [Maybe](Maybe), [FutureW](FutureW], [Xor](Xor), [Ior](Ior), [Try](Try), [FeatureToggle](FeatureToggle), Either1-5, ListX, DequeX, SetX, SortedSetX, PStackX, PVectorX, POrderedSetX, PQueueX, PBagX, AnyMValue, AnyMSeq, LazyFutureStream, ReactiveSeq) all have in built native for comprehension operators forEach2-4.

For comprehensions simplify nested flatMap operations. forEach operators accept 2-4 additional functions (for forEach2-4) which are then applied in nested fashion via flatMap and map. 

E.g. this nested set of operations on a Maybe could be rewritten

```java
Maybe.just(2)
     .flatMap(n->loadById(n).map(r->n*r))

//if loadById returns 3 we get  Maybe[6]

```

as

```java
Maybe.just(2)
     .forEach2(this::loadById,(n,r)->n*r)
```     
   
## Resources

* [Cyclops Java by Example N-Queens](https://medium.com/@johnmcclean/cyclops-java-by-example-n-queens-7cacbb05f684#.mryfubd9n)
* [Idiomatic Scala : The For Comprehension](http://nerd.kelseyinnis.com/blog/2013/11/12/idiomatic-scala-the-for-comprehension/)

## Example

Add all combinations of numbers in two lists together

```java
ListX.of(1, 2, 3)
     .forEach2(a -> Arrays.asList(0, 1, 2, 3, 4, 5, 6, 7, 8, 9), 
              (a , b) -> a + b);

//List[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 3, 4, 5, 6, 7, 8,9, 10, 11, 12]
```