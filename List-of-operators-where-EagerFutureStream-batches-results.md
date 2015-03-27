In some cases you can use xxxxFutures operators instead on the EagerFutureStream as a direct equivalent.
Alternatively you can convert into a LazyFutureStream for the duration of the operation.e.g


      EagerFutureStream.parallelCommonBuilder()
                       .react(()->callService1(),()->callService2())
                       .convertToLazyStream()
                       .zip(otherStream)
                       .map(this::streamProcessZip)
                       .convertToEagerStream()  //batching occurs here
                       . continue processing

* limit
* skip
* concat
* slice
* zip
* zipWithIndex
* scanLeft
* scanRight
* reverse
* shuffle
* skipWhile
* skipUntil
* limitWhile
* intersperse
* distinct
* partition
* splitAt
* combineLatest
* withLatest
* batchXXX
* shard