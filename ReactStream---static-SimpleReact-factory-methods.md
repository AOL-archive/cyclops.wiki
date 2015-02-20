The com.aol.simple.react.ReactStream class defines a number of static factory methods for SimpleReact. There are equivalent methods for Lazy and Eager Streams.

### Lazy :
Lazy Streams aren't evaluated until a terminal operation is applied by the user (e.g. SimpleReact's run method, or forEach, Collect etc from the JDK)

* Stage<U> lazy(U... array)
* SimpleReact lazy()
* SimpleReact lazy(ExecutorService executor)
* SimpleReact lazy(RetryExecutor retry)
* SimpleReact lazy(ExecutorService executor, RetryExecutor retry)

### Eager :
Eager streams are evaluated immediately and concurrent execution starts as soon as they are encountered.

* Stage<U> eager(U... array)
* SimpleReact eager()
* SimpleReact eager(ExecutorService executor)
* SimpleReact eager(RetryExecutor retry)
* SimpleReact eager(ExecutorService executor, RetryExecutor retry)