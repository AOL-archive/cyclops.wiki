simple-react 0.99.7 and above introduce Scheduling for LazyFutureStreams and SequenceM

# Cron based Scheduling

Send one element of a Stream through every second.

```java
LazyFutureStream.of(1,2,3,4)
                .peek(System.out::println)
                .schedule("* * * * * ?", ex)
```
This will print 1 2 3 4 With a new line per second.

We can connect to the output of this stream

```java
HotStream connectable = LazyFutureStream.of(1,2,3,4)
                                        .peek(System.out::println)
                                        .schedule("* * * * * ?", ex);
```
And further process the connected Stream, in this case only processing one element per day via the debounce operator
```java
LazyFutureStream.of(1,2,3,4)
                .peek(System.out::println)
                .schedule("* * * * * ?", ex)
                .connect()
                .debounce(1,TimeUnit.DAYS)
                .peek(this::writeToDB)
                .toList()
```

## FixedRate

This time we will execute the Stream every second using a Fixed Rate delimiter

```java
LazyFutureStream.of(1,2,3,4)
                .peek(System.out::println)
                .scheduleFixedRate(1000, ex)
                .connect()
                .debounce(1,TimeUnit.DAYS)
                .peek(this::writeToDB)
                .toList()
```

## FixedDelay

This time we will execute the Stream every second using a Fixed Delay delimiter

```java
LazyFutureStream.of(1,2,3,4)
                .peek(System.out::println)
                .scheduleFixedDelay(2000, ex) //2 secs after previous element passes through
                .connect()
                .debounce(1,TimeUnit.DAYS)
                .peek(this::writeToDB)
                .toList()
```