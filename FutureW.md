# FutureW(rapper)

## Why?

CompletableFuture has a non-standard API, FutureW provides a more standard API with all of cyclops-react advanced features.

### Stream

![Stream](https://cloud.githubusercontent.com/assets/9964792/20499883/46ad8acc-b02b-11e6-8c61-5c6f52850366.png)

### Optional

![Optional](https://cloud.githubusercontent.com/assets/9964792/20499879/42b23440-b02b-11e6-8466-796b0e93d3df.png)

### CompletableFuture 

![CompletableFuture](https://cloud.githubusercontent.com/assets/9964792/20499873/3b81a890-b02b-11e6-8607-eaf69ae60b1c.png)

### FutureW
![FutureW](https://cloud.githubusercontent.com/assets/9964792/20499890/4c20ed3c-b02b-11e6-8315-e3a60116ae83.png))

## Features

### Quorum support

Return a List of results of a quorum of FutureWs

```java
FutureW<Integer> one = FutureW.ofSupplier(()->1);
FutureW<Integer> two = FutureW.ofSupplier(()->2);
FutureW<Integer> three = FutureW.future(); //started but not complete
FutureW<ListX<Integer>> strings = FutureW.quorum(status -> status.getCompleted() > 1,
                                                   ,one,two,three);
               

assertThat(strings.get().size(), is(greaterThan(1)));
```	

### First success


```java
FutureW<Integer> ft = FutureW.future();
FutureW<Integer> ft = FutureW.ofError(new NoSuchElementException());
FutureW<Integer> result = FutureW.firstSuccess(FutureW.ofSupplier(()->1),ft);
               
ft.complete(10);
assertThat(result.get(), is(equalTo(1)));
```