# Persistent Collections

The [cyclops.data package](https://github.com/aol/cyclops-react/tree/master/cyclops/src/main/java/cyclops/data) contains a range of persistent (immutable shared memory) collections.

## Lists

### Core Lists

[Interface ImmutableList](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableList.java)

1. Seq - a persistent linked list
1. NonEmptyList - a persistent linked list with a least one value
1. LazySeq - a lazy persistent linked list (like Stream in Scala or Vavr)
1. IntMap - a persistent 'arraylist' type list backed by a PatriciaTrie
1. Vector - a persistent 'arraylist' type list backed by a bit mapped array trie

### Special Lists / List Like Data Structures or Sequences

1. LazyString
1. HList - Heterogenous List
1. Zipper - focus and update a point within a List
1. DifferenceList - A List with an efficient append operation
1. Enumeration - a walkable generic sequence

## Sets

### Core Sets

[Interface ImmutableSet](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableSet.java)

1. HashSet
1. TrieSet
1. Bag

### SortedSets Sets

[Interface ImmutableSortedSet](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableSortedSet.java)

1. TreeSet

## Queues

### Core Queues


[Interface ImmutableQueue](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableQueue.java)

1. BankersQueue

## Maps

### Core Maps

[Interface ImmutableMap](https://github.com/aol/cyclops-react/blob/master/cyclops/src/main/java/cyclops/data/ImmutableMap.java)

1. HashMap
1. LinkedMap
1. TreeMap
1. DMap

## Other Collection-like Data Structures

1. Range - represents an unconstrained generic (T) range of values
2. Enumeration - represents an unconstrained reversible path through a generic (T) sequence of values 
3. DIET - Discrete Interval Encoded Tree