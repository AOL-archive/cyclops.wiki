# The MonadicValue interface

A [MonadicValue](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/MonadicValue.html) represents a Value that is also a monad. It has two sub-interfaces MonadicValue1 and MonadicValue2 which define flatMap methods for Monads with 1 type parameter and 2 type parameters respectively.

In cyclops-react it has the following methods

* map : allows users to visit present and null states
* anyM : convert this MonadicValue to an AnyM
* unit : create a new instance of this MonadicValue type
* nest : cojoin, nest this MonadicValue inside an instance of the same type
* coflatMap : transform this MonadicValue with a user supplied function that takes this MonadicValue as an input parameter and returns a new value which will be wrapped inside a new instance of a MonadicValue of the same type

## Example

```java

Maybe.just(10) 
     .coflatMap(maybe-> maybe.isPresent()? maybe.get() : -1);
     
//Maybe[10]
```

## Implementations

CompletableFutureTValue, Eval.Module.Always, Eval.Module.Later, EvalTValue, FeatureToggle.Disabled, FeatureToggle.Enabled, FutureW, FutureWTValue, Ior.Both, Ior.Primary, Ior.Secondary, Maybe.Just, Maybe.Lazy, Maybe.Nothing, MaybeTValue, OptionalTValue, Try.Failure, Try.Success, TryTValue, Xor.Primary, Xor.Secondary, XorTValue
