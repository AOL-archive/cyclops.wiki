# SimpleReact Provides 3 Streams

EagerFutureStream and LazyFutureStream get all the functionality in this page.

SimpleReactStream is a simpler, more focused API with only the SimpleReact Core API features.

# SimpleReact Core API
The core SimpleReact API remains very simple. Although it has expanded slightly since the initial release it is today :-

* with
* then
* doOnEach
* retry
* onFail
* capture
* block
* allOf
* anyOf
* run
* toQueue
* flatMap
* peek
* filter
* merge

These are the concurrent non-blocking operations (except for block!) that represent the core of the API.

#java.util.stream.Stream

With SimpleReact v0.3 we have also added all the methods of the Stream api to this :+1: 

* filter(Predicate<? super T>)
* map(Function<? super T, ? extends R>)
* mapToInt(ToIntFunction<? super T>)
* mapToLong(ToLongFunction<? super T>)
* mapToDouble(ToDoubleFunction<? super T>)
* flatMap(Function<? super T, ? extends Stream<? extends R>>)
* flatMapToInt(Function<? super T, ? extends IntStream>)
* flatMapToLong(Function<? super T, ? extends LongStream>)
* flatMapToDouble(Function<? super T, ? extends DoubleStream>)
* distinct()
* sorted()
* sorted(Comparator<? super T>)
* peek(Consumer<? super T>)
* limit(long)
* skip(long)
* forEach(Consumer<? super T>)
* forEachOrdered(Consumer<? super T>)
* toArray()
* toArray(IntFunction<A[]>)
* reduce(T, BinaryOperator<T>)
* reduce(BinaryOperator<T>)
* reduce(U, BiFunction<U, ? super T, U>, BinaryOperator<U>)
* collect(Supplier<R>, BiConsumer<R, ? super T>, BiConsumer<R, R>)
* collect(Collector<? super T, A, R>)
* min(Comparator<? super T>)
* max(Comparator<? super T>)
* count()
* anyMatch(Predicate<? super T>)
* allMatch(Predicate<? super T>)
* noneMatch(Predicate<? super T>)
* findFirst()
* findAny()
* builder()
* empty()
* of(T)
* of(T...)
* iterate(T, UnaryOperator<T>)
* generate(Supplier<T>)
* concat(Stream<? extends T>, Stream<? extends T>)

#org.jooq.lambda.Seq

And we have also implemented Seq, which adds the following functions 

* stream()
* concat(Stream<T>)
* concat(T)
* concat(T...)
* cycle()
* zip(Seq<U>)
* zip(Seq<U>, BiFunction<T, U, R>)
* zipWithIndex()
* foldLeft(U, BiFunction<U, ? super T, U>)
* foldRight(U, BiFunction<? super T, U, U>)
* scanLeft(U, BiFunction<U, ? super T, U>)
* scanRight(U, BiFunction<? super T, U, U>)
* reverse()
* shuffle()
* shuffle(Random)
* skipWhile(Predicate<? super T>)
* skipUntil(Predicate<? super T>)
* limitWhile(Predicate<? super T>)
* limitUntil(Predicate<? super T>)
* intersperse(T)
* duplicate()
* partition(Predicate<? super T>)
* splitAt(long)
* splitAtHead()
* slice(long, long)
* toCollection(Supplier<C>)
* toList()
* toSet()
* toMap(Function<T, K>, Function<T, V>)
* toString(String)
* minBy(Function<T, U>)
* minBy(Function<T, U>, Comparator<? super U>)
* maxBy(Function<T, U>)
* maxBy(Function<T, U>, Comparator<? super U>)
* ofType(Class<U>)
* cast(Class<U>)
* groupBy(Function<? super T, ? extends K>)
* groupBy(Function<? super T, ? extends K>, Collector<? super T, A, D>)
* groupBy(Function<? super T, ? extends K>, Supplier<M>, Collector<? super T, A, D>)
* join()
* join(CharSequence)
* join(CharSequence, CharSequence, CharSequence)
* of(T)
* of(T...)
* empty()
* iterate(T, UnaryOperator<T>)
* generate()
* generate(T)
* generate(Supplier<T>)
* seq(Stream<T>)
* seq(Iterable<T>)
* seq(Iterator<T>)
* seq(Map<K, V>)
* seq(Optional<T>)
* cycle(Stream<T>)
* unzip(Stream<Tuple2<T1, T2>>)
* unzip(Stream<Tuple2<T1, T2>>, Function<T1, U1>, Function<T2, U2>)
* unzip(Stream<Tuple2<T1, T2>>, Function<Tuple2<T1, T2>, Tuple2<U1, U2>>)
* unzip(Stream<Tuple2<T1, T2>>, BiFunction<T1, T2, Tuple2<U1, U2>>)
* zip(Stream<T1>, Stream<T2>)
* zip(Stream<T1>, Stream<T2>, BiFunction<T1, T2, R>)
* zipWithIndex(Stream<T>)
* foldLeft(Stream<T>, U, BiFunction<U, ? super T, U>)
* foldRight(Stream<T>, U, BiFunction<? super T, U, U>)
* scanLeft(Stream<T>, U, BiFunction<U, ? super T, U>)
* scanRight(Stream<T>, U, BiFunction<? super T, U, U>)
* unfold(U, Function<U, Optional<Tuple2<T, U>>>)
* reverse(Stream<T>)
* shuffle(Stream<T>)
* shuffle(Stream<T>, Random)
* concat(Stream<T>...)
* duplicate(Stream<T>)
* toString(Stream<?>)
* toString(Stream<?>, String)
* toCollection(Stream<T>, Supplier<C>)
* toList(Stream<T>)
* toSet(Stream<T>)
* toMap(Stream<Tuple2<K, V>>)
* toMap(Stream<T>, Function<T, K>, Function<T, V>)
* slice(Stream<T>, long, long)
* skip(Stream<T>, long)
* skipWhile(Stream<T>, Predicate<? super T>)
* skipUntil(Stream<T>, Predicate<? super T>)
* limit(Stream<T>, long)
* limitWhile(Stream<T>, Predicate<? super T>)
* limitUntil(Stream<T>, Predicate<? super T>)
* intersperse(Stream<T>, T)
* partition(Stream<T>, Predicate<? super T>)
* splitAt(Stream<T>, long)
* splitAtHead(Stream<T>)
* ofType(Stream<T>, Class<U>)
* cast(Stream<T>, Class<U>)
* groupBy(Stream<T>, Function<? super T, ? extends K>)
* groupBy(Stream<T>, Function<? super T, ? extends K>, Collector<? super T, A, D>)
* groupBy(Stream<T>, Function<? super T, ? extends K>, Supplier<M>, Collector<? super T, A, D>)
* join(Stream<?>)
* join(Stream<?>, CharSequence)
* join(Stream<?>, CharSequence, CharSequence, CharSequence)
* filter(Predicate<? super T>)
* map(Function<? super T, ? extends R>)
* mapToInt(ToIntFunction<? super T>)
* mapToLong(ToLongFunction<? super T>)
* mapToDouble(ToDoubleFunction<? super T>)
* flatMap(Function<? super T, ? extends Stream<? extends R>>)
* flatMapToInt(Function<? super T, ? extends IntStream>)
* flatMapToLong(Function<? super T, ? extends LongStream>)
* flatMapToDouble(Function<? super T, ? extends DoubleStream>)
* distinct()
* sorted()
* sorted(Comparator<? super T>)
* peek(Consumer<? super T>)
* limit(long)
* skip(long)
* onClose(Runnable)
* close()
* sequential()
* parallel()
* unordered()
* spliterator()
* forEach(Consumer<? super T>)

## Additional operators (RxJava inspired)

***


zipping operators

* combineLatest
* withLatest

sharding operators : 
* shard (map, fn)

Control operators - 

* debounce
* onePer 
* xPer  
* control (fn)
* skipUntil (stream)
* takeUntil (stream)
* jitter
* fixedDelay

Batching operators
* batchBySize
* batchByTime
* batch (fn)

Chunking operators

* chunkSinceLastRead
* chunkSinceLastReadIterator

Futures operators

* limitFutures
* skipFutures
* sliceFutures
* duplicateFutures
* partitionFutures
* splitAtFutures
* zipFutures
* zipFuturesWithIndex

* firstOf 
