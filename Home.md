# Cyclops X wiki

This is a work in progress. For cyclops-react 2 wiki [see here](Old-Wiki-Home)

## Getting started

Add cyclops X as a dependency to your project

```groovy
compile 'com.oath.cyclops:cyclops:x.y.z'
```

## Persistent Collections

The [cyclops.data package](https://github.com/aol/cyclops-react/tree/master/cyclops/src/main/java/cyclops/data) contains a range of persistent (immutable shared memory) collections.

### Lists

#### Core Lists

[Interface ImmutableList](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableList.java)

1. Seq - a persistent linked list
1. NonEmptyList - a persistent linked list with a least one value
1. LazySeq - a lazy persistent linked list (like Stream in Scala or Vavr)
1. IntMap - a persistent 'arraylist' type list backed by a PatriciaTrie
1. Vector - a persistent 'arraylist' type list backed by a bit mapped array trie

#### Special Lists / List Like Data Structures

1. LazyString
1. HList
1. Zipper
1. DifferenceList

### Sets

#### Core Sets

[Interface ImmutableSet](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableSet.java)

1. HashSet
1. TrieSet
1. Bag

#### SortedSets Sets

[Interface ImmutableSortedSet](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableSortedSet.java)

1. TreeSet

### Queues

#### Core Queues


[Interface ImmutableQueue](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableQueue.java)

1. BankersQueue

### Maps

#### Core Maps

[Interface ImmutableMap](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableMap.java)

1. HashMap
1. LinkedMap
1. TreeMap
1. DMap

### Other Collection-like Data Structures

1. Range - represents an unconstrained generic (T) range of values
2. Enumeration - represents an unconstrained reversible path through a generic (T) sequence of values 
3. DIET - Discrete Interval Encoded Tree

## Control Structures

1. Option : a safe optional API
1. Maybe : a lazy and potentially reactive (asynchronous) optional type
1. Either : a sum type representing one of two values
1. Eval : a lazily evaluated expression, with built in memoization and stack-safe recursion (implemented via Trampoline)
1. Try : a type-safe either/sum type that represents a success state or Exceptional state (for a more direct / powerful equivalent of Scala's Try see cyclops.reactive.IO)
1. Validated : an either / sum type that represents Valid and Invalid states, Invalid states can be accumulated
1. Unrestricted : a simplified Free Monad implementation for Java
1. LazyEither/3/4/5 - a suite of lazy and potentially reactive sum types
1. Ior - can be product of arity 2 (e.g. Tuple2 equivalent) with two values present or an either /sum type of arity two with only one of the defined types present.
1. Future - asynchronous control type