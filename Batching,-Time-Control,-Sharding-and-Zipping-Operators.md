### shard

shard allows a Stream to be partitioned by a function into multiple Streams. 

![eagerfuturestream shard](https://cloud.githubusercontent.com/assets/9964792/6780796/374b1e1a-d160-11e4-922a-eaad1c09b56a.png)

### skipUntil

skipUntil drops all elements from the current stream until the Stream provided as a parameter starts emitting data.

![eagerfuturestream skipuntil](https://cloud.githubusercontent.com/assets/9964792/6780814/47a30b6a-d160-11e4-8939-d5a9092827a9.png)

### takeUntil

takeUntil ensures the current Stream emits data until the the supplied Stream starts emitting data (then the current Stream will be closed).

![eagerfuturestream takeuntil](https://cloud.githubusercontent.com/assets/9964792/6780820/5436a7f6-d160-11e4-9fb9-21e5b99a2e75.png)
## Zip operators

###  combineLatest

combineLatest takes the latest values from two Streams, unlike Zip however it does not wait for both Stream to emit new elements. Will use the last from the other Stream when one Stream emits a new element.

![eagerfuturestream combinelatest](https://cloud.githubusercontent.com/assets/9964792/6780833/67914bbc-d160-11e4-9c4a-70cdb049aa1e.png)

### withLatest

withLatest takes the latest value from the current Stream when it emits a new value and combines it with the most recently emitted value from the provided Stream.

![eagerfuturestream withlatest](https://cloud.githubusercontent.com/assets/9964792/6780843/74e40aca-d160-11e4-81d0-34e4aa4784ba.png)

## Control operators

### debounce 

http://whatis.techtarget.com/definition/debouncing

Only allow a single element through within a specified time period, elements that aren't passed through are *dropped*

![eagerfuturestream debounce](https://cloud.githubusercontent.com/assets/9964792/6780859/9ea6b678-d160-11e4-8eb3-4cc174049fda.png)

### onePer & xPer

only allow one (or x) elements through in specified time period - slowing down the overall rate of flow. All elements are passed through.

### fixedDelay

Imposes a fixedDelay between elements as they pass through the Stream

##Batching & Chunking operators

### Batch

Batch takes a function to group elements into batches as they flow through. Provided functions include batchByTime and batchBySize.

![eagerfuturestream batch](https://cloud.githubusercontent.com/assets/9964792/6780846/80928004-d160-11e4-85b1-227f9c7652b6.png)

### chunkSinceLastRead

chunks data passed through since last loop of iteration together into a batch.

![eagerfuturestream chunksincelastread](https://cloud.githubusercontent.com/assets/9964792/6780852/8da2201a-d160-11e4-8940-256209ce9c72.png)