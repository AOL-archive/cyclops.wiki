## EagerFutureStream operations on underlying Futures

EagerFutureSteam operations typically operate on the result of an operation rather than the underlying Stream of CompletableFutures. For example limit works by accepting the first X results and rejecting all subsequent ones.

![eagerfuturestream limit](https://cloud.githubusercontent.com/assets/9964792/6586505/e6c61db6-c771-11e4-8010-e7ad670ae654.png)

limitFutures on the other hand operates on the underlying Futures in much the same way as LazyFutureStream limit does. (LazyFutureStream typically operates on the underlying Futures as they can be infinite in size). e.g.
 
![lazyfuturestream - limit](https://cloud.githubusercontent.com/assets/9964792/6586534/21e1a708-c772-11e4-8f55-1c28fb4d388d.png)

[Behaviour for LazyFutureStream limit *and* EagerFutureStream limitFutures]

The new Future operations are 

limitFutures

skipFutures

![eagerfuturestream - skipfutures](https://cloud.githubusercontent.com/assets/9964792/6587163/a66f7d6e-c778-11e4-9e90-1cc282d517c2.png)


zipFutures

![eagerfuturestream zipfutures](https://cloud.githubusercontent.com/assets/9964792/6587193/24de2268-c779-11e4-95e6-bec4164f9232.png)


zipFuturesWithIndex

![eagerfuturestream zipfutureswithindex](https://cloud.githubusercontent.com/assets/9964792/6587223/7ead9922-c779-11e4-80c8-dc9f9d7a763e.png)


duplicateFutures

![eagerfuturestream duplicatefutures](https://cloud.githubusercontent.com/assets/9964792/6587269/093f4ef0-c77a-11e4-968a-5d98a8b5b250.png)


splitAtFutures

![eagerfuturestream splitatfutures](https://cloud.githubusercontent.com/assets/9964792/6587316/9befc7c0-c77a-11e4-9721-84b56a3f4433.png)


sliceFutures

![eagerfuturestream slicefutures](https://cloud.githubusercontent.com/assets/9964792/6587061/50482ef0-c777-11e4-8c6b-99c311512b29.png)

compared with standard slice 

![eagerfuturestream slice](https://cloud.githubusercontent.com/assets/9964792/6587113/0cd58860-c778-11e4-86b5-4cc05104074f.png)