# Goals

The ultimate goal of this project is to create a powerful platform for functional programming in Java, something that at least begins to rival some of the power available to Scala users while retaining the simplicity and the what-you-see-is-what-you-get benefits of Java.

## Methods

Focusing solely on the end goal of building a powerful, yet simple platform, cyclops will build upon the JDK as a primary source and the broader Java 8 eco-system as a secondary source of libraries and features. The core dependencines in cyclops-react of [jOOλ](https://github.com/jOOQ/jOOL) , [Agrona](https://github.com/real-logic/Agrona) an [pCollections](http://pcollections.org/) all extend the JDK. The cyclops integration libraries take these features further by leveraging [Pivotal Reactor](https://projectreactor.io/) to add [fast lazy extended collection](https://github.com/aol/cyclops/tree/master/cyclops-reactor) instances, or [Derive4j HKT](https://github.com/derive4j/hkt) to encode type-safe, compiler enforced, [Higher Kinded Types in Java](https://github.com/aol/cyclops/tree/master/cyclops-higherkindedtypes). 


