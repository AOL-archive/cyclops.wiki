# What does SimpleReact do?

SimpleReact allows you to easily construct highly concurrent, asynchronous, event-driven dataflows with a simple fluent Api. They are constructed under the hood from JDK 8 Streams of JDK 8 CompletableFutures where tasks are lambda's built with JDK 8 functional interfaces.

# What does SimpleReact do in Plain English? 

SimpleReact sets up multiple threads that move independently through user defined steps (using commands such as then, onFail, merge, peek, filter or capture). You can visualise it as something like this :-


![Visualisation of a SimpleReact dataflow](https://cloud.githubusercontent.com/assets/9964792/5873625/4eae7c94-a2f0-11e4-94dd-7af88085a163.png)

The code to do that could look something like this :-


    new SimpleReact().react(() -> makeRestCall(serviceA), () -> makeRestCall(serviceB), 
                                makeRestCall(serviceC))
                     .then( restResult -> convertToGreenSquare(restResult))
                     .then( GreenSquare input -> convertToOrangeCircle(input))
                     .then( OrangeCircle input -> convertToYellowTriangle(input))
                     .block(Collectors.toSet())
