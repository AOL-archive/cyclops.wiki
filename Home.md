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

