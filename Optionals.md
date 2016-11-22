The [Optionals](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/util/Optionals.html) class contains a lot of useful static methods for working with JDK Optional types.

# Sequence

A sequence operation takes a List / Stream / Collection of Optionals and returns an Optional with a List / Stream / Collection of values. If any Optional supplied in the List / Stream or Collection the returned Optional is empty.

E.g. Sequence with one empty Optional

```java
Optional<Integer> just = Optional.of(10);
Optional<Integer> none = Optional.empty();

Optional<ReactiveSeq<Integer>> maybes = Optionals.sequence(Stream.of(just, none, Optional.of(1)));
//Optional.empty();
```

E.g. Sequence with no empty Optionals

```java
Optional<Integer> just = Optional.of(10);


Optional<ReactiveSeq<Integer>> maybes = Optionals.sequence(Stream.of(just, Optional.of(1)));
//Optional[ReactiveSeq[10,1]]
```

# Accumulate Present

An alternative to sequence is to accumulate only the Optionals that are present and ignore the nulls.

In this example we can use the [String concatonation](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/Monoids.html) [Monoid](https://github.com/aol/cyclops-react/wiki/Monoids-&-Semigroups) to concat the the present Optional values.

```java
Optional<String> just = Optional.of("10");
Optional<String> none = Optional.empty();
        
Optional<String> opts = Optional.accumulatePresent(Monoids.stringConcat,ListX.of(just, none, Optional.of("1")), 
                                                     );
//Optional.of("101")

```

# Zip and combine

We can use Zip to combine an Optional with an Iterable or reactive-streams Publisher. Similarly we can use combine to combine an Optional with another Optional or cyclops-react Value type.

e.g.
```java
Optionals.zip(Optional.of(10),Arrays.asList(20), this::add)
//Optional[30]
 
private int add(int a, int b) {
            return a + b;
}
```

```java

Optionals.combine(Optional.of(10),Optional.of(20), this::add)
//Optional[30]

private int add(int a, int b) {
       return a + b;
}
```