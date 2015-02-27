In version v.1.0.0 Orleans added support for streaming extensions to its the regular programing model. Streaming extensions provide a set of abstractions and APIs that make thinking about and working with stream processing much simpler and more robust. Streaming extensions allow to write reactive applications that react to a sequence of events in a structured way.

Following with the philosophy of [Orleans virtual actors] (https://github.com/dotnet/orleans/wiki/Grains), Orleans streams are also virtual. That is, the stream always exists, it does not have to be explicitly created or destroyed, and it can never fail. Stream are identified by stream ids, which are just logical names for streams comprised from Guids and strings. 

## Programming APIs

Applications interact with streams via familiar RX extensions, very similar in spirit to [.NET RX extensions](https://msdn.microsoft.com/en-us/data/gg577609.aspx). The main difference is that Orleans stream extensions are asynchronous. We had to make them asynchronous to allow **distributed streams** that span machine boundaries. 

Application starts by using a stream provider to get a handle to stream (I will explain what stream provider is later, but for now you can think about it as factory for streams that allows to customize stream semantics):

     IStreamProvider streamProvider = base.GetStreamProvider("SimpleStreamProvider"); 
     IAsyncStream<int> stream = streamProvider.GetStream<int>(Guid, "MyStreamNamespace"); 

[`Orleans.Streams.IAsyncStream<T>`](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncStream.cs) is a logical strongly type handle to the virtual stream. It is similar in spirit to Grain Reference. Both calls to `GetStreamProvider` and `GetStream` are purely local calls. 

`IAsyncStream<T>` implements both [`Orleans.Streams.IAsyncObservable<T>`](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncObservable.cs) and [`Orleans.Streams.IAsyncBatchObserver<T>`](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncObserver.cs)
That way application can now use the stream to either produce new events into the stream by using `Orleans.Streams.IAsyncObserver<T>` or subscribe to a stream by using `Orleans.Streams.IAsyncObservable<T>`in order to consume events.

In order to produce events into the stream application can just call `stream.OnNextAsync`.

In order to subscribe to the stream application can call `stream.SubscribeAsync(onNextAsync, onErrorAsync, onCompletedAsync)`. The arguments to `SubscribeAsync` can either be an object that implements the `IAsyncObserver` interface or just any combination of the lambda functions to process incoming events. `SubscribeAsync` returns a [`StreamSubscriptionHandle<T>`](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/StreamSubscriptionHandle.cs) which is an opaque handle that can be used to unsubscribe from the stream (similar in spirit to an asynchronous version of IDisposable).


Orleans stream are **reliable** and all their lifecycle is managed transparently by the Orleans streaming runtime. Specifically, Orleans uses a runtime components called **Streaming Pub Sub** which servers as a rendezvous for stream consumers and stream producers. The Pub Sub tracks all stream subscriptions, persist them and matches stream consumers with stream producers. In addition to Pub Sub, Orleans streaming runtime delivers events from producers to consumers, manages all the runtime resources allocated for actively used streams, and transparently garbage collets runtime resources from unused streams.

Orleans streams work uniformly across grains and Orleans clients. That is, exactly the same APIs can be used inside a grain and in Orleans client to both produce and consume events. This greatly simplifies the application logic, making special client-side APIs, such as Grain Observers, redundant.


**TBD - this wiki is not final, we are in the process of writing more documentation for streams.**
***


## Stream Providers


## Persistent Streams over Queues
