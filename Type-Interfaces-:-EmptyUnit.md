# The Unit interface

The [EmptyUnit](http://static.javadoc.io/com.aol.simplereact/cyclops-react/1.0.2/com/aol/cyclops/types/EmptyUnit.html) interface defines an emptyUnit method that creates an empty instance of the concrete type.

EmptyUnit contains a single method

* emptyUnit : create a new instance of the concrete type of the EmptyUnit with the supplied generic parameter


## Examples

```java
AnyM<String> list = AnyM.fromList(ListX.of(1,2,3))
                           .emptyUnit(); //AnyM[List()]
```


## Implementations

AnyM<T>, AnyMSeq<T>, AnyMValue<T>
