# Eval : monadic evaluation

Eval allows us to chain operations that are evaluated lazily (or lazily with caching / memoization). Eval is a stack-safe control type, tail-recursive calls to Eval within map / flatMap operations are trampolined. Eval can be used to safely implement recursive algorithms in Java.

## Creating an Eval

### now

now creates an Eval eagerly, but all chained operations are deferred / lazy

```java
Eval<Integer> eager = Eval.now(10);

Eval<Integer> lazy = eager.map(i->i*2);

```
### later

later creates an Eval lazily, that will be evaluated only once no matter how many times get is called

```java
Eval<Integer> lazy = Eval.later(this::expensiveMethod);

lazy.get(); //triggers expensiveMethod
lazy.get(); //returns cached value

```
Subsequent map / flatMap calls are also evaluated only once (and lazily)

### always

always creates an Eval lazily, but is evaluated repeatedly with get() is called

```java
Eval<Integer> lazy = Eval.always(this::expensiveMethod);

lazy.get(); //triggers expensiveMethod
lazy.get(); //triggers expensiveMethod

```

![Eval](https://cloud.githubusercontent.com/assets/9964792/20500815/ee7fa02a-b02e-11e6-83ad-745d8934d7c5.png)

