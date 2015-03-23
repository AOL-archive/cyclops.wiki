## LazyFutureStream operations on underlying Futures

Some LazyFutureSteam operations operate on the underlying futures rather than their results (e.g. limit and skip) but most operate on the result of an operation rather than the underlying Stream of CompletableFutures. Events are triggered when a result completes. In some cases it may be more efficient or useful to perform Stream operations on the underlying Futures. These methods typically end with ****Futures suffix.




zipFutures

![eagerfuturestream zipfutures](https://cloud.githubusercontent.com/assets/9964792/6587193/24de2268-c779-11e4-95e6-bec4164f9232.png)


zipFuturesWithIndex

![eagerfuturestream zipfutureswithindex](https://cloud.githubusercontent.com/assets/9964792/6587223/7ead9922-c779-11e4-80c8-dc9f9d7a763e.png)


duplicateFutures

![eagerfuturestream duplicatefutures](https://cloud.githubusercontent.com/assets/9964792/6587269/093f4ef0-c77a-11e4-968a-5d98a8b5b250.png)

