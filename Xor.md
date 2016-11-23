# Xor : eXclusive Or
 
[Xor](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/Xor.html) is a 'Right' (or primary type) biased disjunct union. Often called Either, but in a generics heavy Java world Xor is half the length of Either.

No 'projections' are provided, swap() and secondaryXXXX alternative methods can be used instead.

## Class Hierarchy

![Xor](https://cloud.githubusercontent.com/assets/9964792/20565918/43fd0134-b18b-11e6-824e-eaef9b281fc6.png)

[Xor](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/Xor.html) inherits from the following cyclops types (and others) [ApplicativeFunctor](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-ApplicativeFunctor), [Filterable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Filterable), [Foldable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Foldable), [Functor](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Functor), [MonadicValue1](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-MonadicValue1), [To](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-To), [Value](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Value),[Visitable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Visitable) and [Zippable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Zippable).


## Examples 

### A member variable

Xor is used to represent values that can be one of two states (for example a validation result, either everything is ok - or we have an error).
It can be used to avoid a common design anti-pattern where an Object has two fields one of which is always null (or worse, both are defined as Optionals).

```java
public class Member{
   Xor<SeniorTeam,JuniorTeam> team;      
}

Rather than

public class Member{
   @Setter
   SeniorTeam seniorTeam = null;
   @Setter
   JuniorTeam juniorTeam = null;      
    
}
```

Xor's have two states
1. Primary : Most methods operate naturally on the primary type, if it is present. If it is not, nothing happens.
1. Secondary : Most methods do nothing to the secondary type if it is present. 

To operate on the Secondary type first call swap() or use secondary analogs of the main operators.

### Instantiating 

Instantiating  an Xor - Primary

```java
Xor.primary("hello").map(v->v+" world") 
//Xor.primary["hello world"]
```

Instantiating an Xor - Secondary
```java
Xor.secondary("hello").map(v->v+" world") 
//Xor.seconary["hello"]
```

### Accumulate Secondary

Xor can operate (via map/flatMap) as a Functor / Monad and via combine as an ApplicativeFunctor

Values can be accumulated via 
```java
Xor.accumulateSecondary(ListX.of(Xor.secondary("failed1"),
                                 Xor.secondary("failed2"),
                                 Xor.primary("success")),
                                 Semigroups.stringConcat)
 
//failed1failed2

Xor<String,String> fail1 = Xor.secondary("failed1");
fail1.swap().combine((a,b)->a+b)
            .combine(Xor.secondary("failed2").swap())
            .combine(Xor.<String,String>primary("success").swap())
   
//failed1failed2
```

Conversely accumulatePrimary is also available.

### Applicative Functor

Combine values of any type asynchronously

```java

Xor.primary(10)
   .combine(Maybe.just(10),(a,b)->a+b);
//Primary[20]

```

## orElse / coflatMap

orElse and coflatMap can be used to manage Xor's that aren't present and provide a default value.

```java

int result = Xor.primary(10)
                .orElse(-1); //10

int result = Xor.secondary("hello")
                .orElse(-1); //-1

Xor.secondary()
   .coflatMap(xor->xor.visit(s->10,p->p); //Xor.Primary[10]
```

## Pattern matching

We can use the visit method to execute a function depending on whether the Xor is primary or secondary

```java

Xor.secondary(10)
   .visit(s->"This is secondary",p->"This is primary"); //returns This is secondary
      
Xor.primary(10)
   .visit(s->"This is secondary",p->"This is primary"); //returns This is primary

```