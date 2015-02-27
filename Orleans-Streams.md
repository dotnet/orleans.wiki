In version v.1.0.0 Orleans added support for streaming extensions to its the regular programing model. Streaming extensions provide a set of abstractions and APIs that make thinking about and working with stream processing much simpler and more robust. Streaming extensions allow to write reactive applications that react to a sequence of events in a structured way.

Following with the philosophy of [Orleans virtual actors] (https://github.com/dotnet/orleans/wiki/Grains), Orleans streams are also virtual. That is, the stream always exists, it does not have to be explicitly created or destroyed, and it can never fail. Stream are identified by stream ids, which are just logical names for streams. 

## Programming APIs

Applications interact with streams via familiar RX extensions, very similar in spirit to [.NET RX extensions](https://msdn.microsoft.com/en-us/data/gg577609.aspx). The main difference is that Orleans stream extensions are asynchronous. We had to make them asynchronous to allow **distributed streams** that span machine boundaries. Stream consumer can subscribe to a stream by using [Orleans.Streams.IAsyncObservable<T>](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncObservable.cs). Stream producers can produce to a stream by using [Orleans.Streams.IAsyncObserver<T>](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncObserver.cs)

Application starts by using a stream provider to get a handle to stream (I will explain what stream provider is later, but for now you can think about it as factory for streams that allows to customize stream semantics):

     IStreamProvider streamProvider = base.GetStreamProvider("SimpleStreamProvider"); 
     IAsyncStream<int> stream = streamProvider.GetStream<int>(Guid, "MyStreamNamespace"); 

[`IAsyncStream<T>`](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncStream.cs) is a logical strongly type handle to the virtual stream. It is similar in spirit to Grain Reference. Both calls to `GetStreamProvider` and `GetStream` are purely local calls. 

Application can now use the `stream` to either produce new events into the stream or subscribe to consume events.
`IAsyncStream<T>` implements both [`IAsyncObservable<T>`](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncObservable.cs) and [`IAsyncBatchObserver<T>`](https://github.com/dotnet/orleans/blob/master/src/Orleans/Streams/Core/IAsyncObserver.cs)

The Orleans streaming runtime manages all the lifecycle of streams.


**TBD - this wiki is not final, we are in the process of writing more documentation for streams.**
***


## Stream Providers


## Persistent Streams over Queues
