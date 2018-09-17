# Seq

Seq is an eager, purely functional singly LinkedList. Seq consists of a head element and a self-recursive tail.

![class diagrams-seq](https://user-images.githubusercontent.com/9964792/45619411-15866480-ba71-11e8-88bd-77d4340ace94.png)

Each node consists either of a Cons  (which represents a value that is present) or Nil which represents the termination of the List (an empty Seq is just a Nil node).

![class diagrams-seq 1](https://user-images.githubusercontent.com/9964792/45619448-377fe700-ba71-11e8-95a9-7f0bd38adf0b.png)

## Usage

Seq instances can be created via creational methods such as of, generate, fill and iterate. E.g.

```java
Seq<Integer> list = Seq.of(1,2,3);
```

Like [LazySeq](X-LazySeq), [Vector](X-Vector), [LazyString](X-LazyString), [IntMap](X-IntMap), [DifferenceList](X-DifferenceList) and [NonEmptyList](X-NonEmptyList) Seq implements [ImmutableList](http://www.javadoc.io/doc/com.oath.cyclops/cyclops/10.0.0-FINAL).

```java
ImmutableList<Integer> imList = Seq.of(10,20,30);
```

## Safe APIs

Unlike the Java Collection APIs Seq will not allow users to perform operations directly that might throw an exception - for example it is not possible to call 'head' (extract the first value) on an Empty Seq, instead we can use an overloaded method that accepts a default such as headOrElse, or a fold.

E.g. in the example below first is assigned to 1
```java
Integer first = Seq.of(1,2,3)
                   .headOrElse(-1);

```

Similarly extracting a value at a given index returns an [Option](X-Option) type, if an out-of-range index is specified Option.none is returned.

```java
Option<Integer> opt = Seq.of(1,2,3)
                         .get(1000);
//opt None
```

For updates and deletions set & deletions can be used that will return an [Either](X-Either) that captures an error type when out-of-bounds changes are performed. The updated Seq is returned as the default / right sided type, or the actual size of the Seq is returned in the out-of-bounds case as the left sided Either.

```java
Either<Integer,Seq<Integer> delete = Seq.of(1,2,3)
                                        .delete(1000);
//delete Either[3]
```

removeAt and deleteAt are equivalent methods that simply return a Seq, if the index supplied is out-of-bounds, the Seq is returned unchanged

```java
Seq<Integer> remove = Seq.of(1,2,3)
                         .removeAt(1000);
//remove Seq[1,2,3]
```

## Pattern Matching on Seq

We can use the pattern matching API to safely extract values from a Seq
```java
Seq<Integer> list = Seq.of(1,2,3);
int first = MatchType(list).with(Case(nel->nel.head()),
                                 Case(empty->-1));

int first2 = list.fold(s->s.head(),e->-1);
```