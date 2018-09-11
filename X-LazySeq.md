# LazySeq

LazySeq is a totally Lazy LinkedList, both the head and the tail are lazily evaluated. It contrasts with Seq (which is an eager LinkedList) and ReactiveSeq (which represents a lazy stream of ephemeral data). LazySeq is both lazy and a persistent shared memory data structure.


A LazySeq consists of a lazily evaluated head and a lazily evaluated tail.

![lazyseq](https://user-images.githubusercontent.com/9964792/45359878-d7e39080-b5c5-11e8-831a-f301577eeb74.png)

Each node of a LazySeq consists either of a Cons (which represents a value that is present) or Nil which represents the termination of the List (a LazySeq which only consists of a Nil node is an empty List).

