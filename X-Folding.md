# Folds

Folds allow us to break apart the internal structure of a Cyclops data type and execute a function across it's contents. Some typical use cases include

1. Executing an aggregation function across the contents of a Seq, Vector, ReactiveSeq or other non-scalar data structure
1. Handling the case where an Option has Some value separately from where it has None.

## Examples

### Summing the contents of a List (Seq)

```java
int res = Seq.of(1,2,3)
             .foldLeft(0,(a,b)->a+b);
//6
```

### Handling Option.some and Option.none

```java
int defaultValue = -1;
Option<Integer> none = Option.none();
int res = none.fold(some->some,()->defaultValue);
//-1 (defaultValue)

```

#