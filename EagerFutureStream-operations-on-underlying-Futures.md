## EagerFutureStream operations on underlying Futures

EagerFutureSteam operations typically operate on the result of an operation rather than the underlying Stream of CompletableFutures. For example limit works by accepting the first X results and rejecting all subsequent ones.

![eagerfuturestream limit](https://cloud.githubusercontent.com/assets/9964792/6586505/e6c61db6-c771-11e4-8010-e7ad670ae654.png)

limitFutures on the other hand operates on the underlying Futures in much the same way as LazyFutureStream limit does. (LazyFutureStream typically operates on the underlying Futures as they can be infinite in size). e.g.
 
![lazyfuturestream - limit](https://cloud.githubusercontent.com/assets/9964792/6586534/21e1a708-c772-11e4-8f55-1c28fb4d388d.png)

[Behaviour for LazyFutureStream limit *and* EagerFutureStream limitFutures]

The new Future operations are 

limitFutures

skipFutures

sliceFutures

zipFutures

zipFuturesWithIndex

duplicateFutures

splitAtFutures
