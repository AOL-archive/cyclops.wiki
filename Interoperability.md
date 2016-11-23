# Interoperability

Maximizing interoperability of cyclops across the broad Java 8 eco-system and the JDK is a key component, essential to meeting the [project's core goal](Project-goals).

## Java 8 eco-system

![Java 8 eco-system](https://cloud.githubusercontent.com/assets/9964792/20569844/69991dfc-b199-11e6-9e42-337ec91cc497.png)

## Interop via Iterable

Very many Java classes implement Iterable (not only JDK collections but also Javaslang and Functional Java collections / value types). By both implementing Iterable on our own types and accepting Iterables as inputs within our APIs we maximize interoperability with libraries that also make use of Iterable.

## Interop via Publisher

The Reactive Streams API defines a standard for interoperability between data producers and data consumers. By implementing Reactive Streams Publishers across our types we ensure that libraries such as Pivotal's Reactor and RxJava 2 can reuse them out of the box. Likewise we can further maximize interoperability by accepting Publishers within our APIs too.

## Fluent type conversion & custom operators

Interopability is further maximized when libraries support Fluent conversion between types of one kind to another. In cyclops this is achieved by the [To interface](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-To). 

## AnyM

AnyM is a mechanism whereby we can abstract over any Java Functor and Monad types, this is done by writing once only, if neccessary, an Adapter that help cyclops execute the appropriate map and flatMap methods.

## Higher Kinded Types

The encoding of Derive4j HKTs allows cyclops-react to accept 3rd party types encoded in such a manner into it's APIs in way that maintains full type information.

## Recommended libaries

Lombok, Derive4j and Immutables can significantly reduce boiler plate code in Java - particularly when generating case classes and Algebraic Data Types. [Lombok's val](https://projectlombok.org/features/val.html) also helps with Java's verbosity when working with large generic signatutes.

## Further reading

* [Introduction to cyclops-react](http://www.slideshare.net/JohnMcClean2/introduction-to-cyclopsreact)
* [Unifying the Java 8 Cambrian Explosion with cyclops-react](https://medium.com/@johnmcclean/unifying-the-java-8-cambrian-explosion-with-cyclops-react-5cbf62c380e2#.6g1aj6j7a)
* [cyclops-react organizes the Java 8 Cambrian Explosion](https://blog.jooq.org/2016/05/12/cyclops-react-organises-the-cambrian-explosion-of-java-8-libraries/)

