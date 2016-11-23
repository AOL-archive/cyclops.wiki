# Inclusive Or
[Ior](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/Ior.html) can be one of Primary, Secondary or Both Primary and Secondary, and as such it can behave either like a product (Tuple) or sum (either) type. As an Either or Union type, it is right biased. Primary and Secondary are used instead of Right & Left.

[Ior](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/Ior.html) inherits from the following cyclops types (and others) [ApplicativeFunctor](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-ApplicativeFunctor), [Filterable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Filterable), [Foldable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Foldable), [Functor](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Functor), [MonadicValue1](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-MonadicValue1), [To](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-To), [Value](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Value),[Visitable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Visitable) and [Zippable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Zippable).

Loosely based on [Ior from Cats](http://eed3si9n.com/herding-cats/Ior.html), Ior does not accumulate values automatically on flatMap. Future releases will allow Ior to accumulate primary and secondary values simultaneously.

Right' (or primary type) biased disjunct union.
No 'projections' are provided, swap() and secondaryXXXX alternative methods can be used instead.

```java
Ior.<Integer,Integer>primary(10)
   .map(i->i+1);
//Ior.primary[11]

Ior.<Integer,Integer>secondary(10)
   .map(i->i+1);
//Ior.secondary[10]

Ior.<Integer,Integer>secondary(10)
   .swap()
   .map(i->i+1);
//Ior.primary[11]

Ior<String,Ingeger> kv = Ior.both("hello",90);
//Ior["hello",90]
```

See also [Ior in Cats](http://eed3si9n.com/herding-cats/Ior.html)

### Accumulate Secondary

Ior can operate (via flatMap) as a  Monad and via combine as an ApplicativeFunctor

Values can be accumulated via 
```java
Ior.accumulateSecondary(ListX.of(Ior.secondary("failed1"),
                                 Ior.secondary("failed2"),
                                 Ior.primary("success")),
                                 Semigroups.stringConcat)
 
//failed1failed2

Ior<String,String> fail1 = Ior.secondary("failed1");
fail1.swap().combine((a,b)->a+b)
            .combine(Ior.secondary("failed2").swap())
            .combine(Ior.<String,String,String>primary("success").swap())
   
//failed1failed2
```

Conversely accumulatePrimary is also available.

### Applicative Functor

Combine values of any type asynchronously

```java

Ior.primary(10)
   .combine(Maybe.just(10),(a,b)->a+b);
//Primary[20]

```

## orElse / coflatMap

orElse and coflatMap can be used to manage Xor's that aren't present and provide a default value.

```java

int result = Ior.primary(10)
                .orElse(-1); //10

int result = Ior.secondary("hello")
                .orElse(-1); //-1

Ior.secondary()
   .coflatMap(xor->xor.visit(s->10,p->p,(b1,b2)->-1); //Ior.Primary[10]
```

## Pattern matching

We can use the visit method to execute a function depending on whether the Ior is primary or secondary

```java

Ior.secondary(10)
   .visit(s->"This is secondary",p->"This is primary",b->"both"); //returns This is secondary
      
Ior.primary(10)
   .visit(s->"This is secondary",p->"This is primary",(b1,b2)->"both"); //returns This is primary
Ior.both(10,20)
   .visit(s->"This is secondary",p->"This is primary",(b1,b2)->"both"); //returns both

```