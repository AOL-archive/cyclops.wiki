# Inclusive Or
[Ior](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/Ior.html) can be one of Primary, Secondary or Both Primary and Secondary, and as such it can behave either like a product (Tuple) or sum (either) type. As an Either or Union type, it is right biased. Primary and Secondary are used instead of Right & Left.

[Ior](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/control/Ior.html) inherits from the following cyclops types (and others) [ApplicativeFunctor](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-ApplicativeFunctor), [Filterable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Filterable), [Foldable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Foldable), [Functor](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Functor), [MonadicValue1](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-MonadicValue1), [To](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-To), [Value](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Value),[Visitable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Visitable) and [Zippable](https://github.com/aol/cyclops-react/wiki/Type-Interfaces-:-Zippable).

Loosely based on [Ior from Cats](http://eed3si9n.com/herding-cats/Ior.html), Ior does not accumulate values automatically on flatMap. Future releases will add accumulate / sequence operations. Can be converted to Xor to accumulate success / failures separately.

Right' (or primary type) biased disjunct union.
No 'projections' are provided, swap() and secondaryXXXX alternative methods can be used instead.

```java
Ior.<Integer,Integer>primary(10).map(i->i+1);
//Ior.primary[11]

Ior.<Integer,Integer>secondary(10).map(i->i+1);
//Ior.secondary[10]

Ior.<Integer,Integer>secondary(10).swap().map(i->i+1);
//Ior.primary[11]

Ior<String,Ingeger> kv = Ior.both("hello",90);
//Ior["hello",90]
```

See also [Ior in Cats](http://eed3si9n.com/herding-cats/Ior.html)