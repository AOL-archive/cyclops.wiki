# Mixed pull / push model
simple-react operates under a mixed pull /push model. simple-react uses a Stream to manage chains of CompletableFutures.

The Stream pulls the chain of CompletableFutures into existance. Data is pushed asynchronously through the chain of CompletableFutures when it is ready.

![screen shot 2015-03-30 at 11 00 14 am](https://cloud.githubusercontent.com/assets/9964792/6895522/20a75074-d6d9-11e4-9349-cd7d5fe2f6c9.png)

The LazyFutureStream forEach operator will pull chains into existence one at a time. For EagerFutureStream and SimpleReactStreams, all chains are created immediately and data starts to push through immediately.

The run operator for LazyFutureStream allows greater managed parallelism, with a controlled number of chains being created at one time.

![screen shot 2015-03-30 at 11 06 56 am](https://cloud.githubusercontent.com/assets/9964792/6921719/7e1db14a-d7be-11e4-8d77-16cf3bbef1b2.png)

### Building push based systems

It is also possible to build push based systems in simple-react. By making use to simple-react asynchronous datastructures as an entry point for external input. See [PushableStreamBuilder](https://github.com/aol/simple-react/wiki/PushableStreamBuilder) and [Pushing data into Java 8 Streams](http://jroller.com/ie/entry/pushing_data_into_java_8) for details on the mechanics of such.

![screen shot 2015-03-30 at 11 10 22 am](https://cloud.githubusercontent.com/assets/9964792/6894997/1312a680-d6d3-11e4-9438-6f86b206e2c5.png)

### Resources

* [PushableStreamBuilder](https://github.com/aol/simple-react/wiki/PushableStreamBuilder)
* [Tutorial : pull / push model](https://medium.com/@johnmcclean/reactive-programming-with-java-8-and-simple-react-pull-push-model-70751d63628f)
* [Queues explained](https://github.com/aol/simple-react/wiki/Queues-explained)
* [Topics explained](https://github.com/aol/simple-react/wiki/Topics-Explained)
* [Signals explained](https://github.com/aol/simple-react/wiki/Signals-Explained)
* [Pushing data into Java 8 Streams](http://jroller.com/ie/entry/pushing_data_into_java_8)

