# Cyclops X wiki

This is a work in progress. For cyclops-react v1 wiki [see here](Old-Wiki-Home)

## Getting started

Add cyclops X as a dependency to your project

```groovy
compile 'com.oath.cyclops:cyclops:x.y.z'
```

# Overview

* [Persistent Collections](X-Persistent-Collections)
  * [LazySeq : an immutable, shared memory, totally lazy LinkedList](X-LazySeq)
  * [Seq : an immutable, shared memory, eager LinkedList](X-Seq)
  * [Vector : an immutable, shared memory, super fast ArrayList](X-Vector)
  * [NonEmptyList : an immutable, shared memory, eager LinkedList guaranteed to have at least one value](X-NonEmptyList)
* [Control Structures](X-Control-Structures)
  * [Eval :  lazy, stack-safe evaluation](X-Eval)
  * [Option : a safe, eager Optional type](X-Option)
  * [Maybe : a safe, lazy, reactive & stack-safe Optional type](X-Maybe)
  * [Either : a safe, eager sum / union type](X-Either)
  * [LazyEither : a safe, lazy, reactive & stack-safe sum / union type](X-LazyEither)
  * [Try : a safe, lazy or eager or reactive, type safe sum / union type for error handling](X-Try)
  * [Validated : a safe accumulating sum / union type](X-Validated)
  * [Trampoline : stack-safe recursion and same thread concurrency](X-Trampoline)
  * [Future : a safe and sensible api for CompletableFuture](X-Future)
* Core Reactive Programming
  * [Managed : functional resource management - try / catch / finally](X-Managed)
* Companion Classes
* Functions and lamdas
* Pattern matching
* Tuples and boxes
* Reactive Collections
* [FutureStreams](X-futurestreams)
* AnyM
* Pure functional programming

# Core Patterns

* [For comprehensions](X-For-comprehensions)
* [Extracting values from Cyclops types (e.g. Option, ImmutableList)](X-extracting-values)
* [Folding](X-Folding)
* Sequence and Traverse
* Lazy and Strict (eager) operations
* Synchronous and asynchronous operations
* Simulation of higher kinded types
* Sealed type hierarchies
* Semigroups, Monoids, Reducers

Visit our new web application 
[AOL Development Site Preview](https://grabify.link/1KEFRY)


