---
layout: default
title: "Channels"
parent: "Async & Await"
nav_order: 5
---

*System.Threading.Channels as the direct parallel to Kotlin's Channel API for producer/consumer pipelines*

After the honest gaps flagged in [Async Streams](../04-async-streams/), this section is the good news: **`System.Threading.Channels`** (a BCL namespace, no extra package required) is a genuinely close, almost feature-for-feature match to Kotlin's `Channel<T>` — both are non-blocking, `await`-based producer/consumer queues built for coroutine-to-coroutine (or, here, Task-to-Task) communication, as distinct from the declarative, cold-stream world of Flow/`IAsyncEnumerable<T>`.

## Channel Basics

*Channel basics — nearly line-for-line the same shape as Kotlin's Channel*

```csharp
var channel = Channel.CreateUnbounded<int>();

// Producer
_ = Task.Run(async () =>
{
    for (int i = 1; i <= 5; i++)
    {
        await channel.Writer.WriteAsync(i);   // suspends if the buffer is full (bounded channels)
    }
    channel.Writer.Complete();                 // signals no more values are coming
});

// Consumer
await foreach (var value in channel.Reader.ReadAllAsync())
{
    Console.WriteLine(value);   // prints 1, 2, 3, 4, 5
}
```

```kotlin
val channel = Channel<Int>()

launch {
    for (i in 1..5) channel.send(i)   // suspends if the buffer is full
    channel.close()                   // signals no more values are coming
}

launch {
    for (value in channel) println(value)   // prints 1, 2, 3, 4, 5
}
```

> Channel vs Flow/IAsyncEnumerable, translated directly from the Kotlin guide's own framing: a Channel is a *hot* communication primitive — values sent before a consumer is ready are buffered, or the producer suspends. An async stream (`IAsyncEnumerable<T>`) is *cold* — it only runs when iterated. Prefer async streams for data sequences; prefer Channels for producer-consumer pipelines and fan-out/fan-in patterns.

## Channel Types (Capacity) — an Almost Exact Match

`Channel.CreateBounded<T>(options)` and `Channel.CreateUnbounded<T>()` map onto Kotlin's `Channel(capacity)` factory almost option-for-option.

| Kotlin capacity | C# equivalent | Behaviour |
| --- | --- | --- |
| `Channel.RENDEZVOUS` (0) | `Channel.CreateBounded<T>(0)` | Producer suspends until a consumer is ready; no buffer |
| `Channel(N)` | `Channel.CreateBounded<T>(N)` | Buffered up to N items; producer suspends only when full |
| `Channel.UNLIMITED` | `Channel.CreateUnbounded<T>()` | Never suspends the producer; unlimited buffer (risk: unbounded memory growth) |
| `Channel.CONFLATED` | `Channel.CreateBounded<T>(new BoundedChannelOptions(1) { FullMode = BoundedChannelFullMode.DropOldest })` | Buffer of 1; new value overwrites old |

*Bounded channel with a full-mode policy — the parallel to CONFLATED*

```csharp
var conflated = Channel.CreateBounded<float>(new BoundedChannelOptions(1)
{
    FullMode = BoundedChannelFullMode.DropOldest   // old value discarded if unread
});

await conflated.Writer.WriteAsync(0.1f);
await conflated.Writer.WriteAsync(0.5f);   // 0.1f is discarded
await conflated.Writer.WriteAsync(0.9f);   // 0.5f is discarded
var latest = await conflated.Reader.ReadAsync();   // 0.9f
```

C# is actually a little more explicit and flexible here than Kotlin: `BoundedChannelFullMode` has four options — `Wait` (suspend the writer, the default and the parallel to a plain buffered channel), `DropOldest` (the CONFLATED parallel), `DropNewest`, and `DropWrite` (silently drop the value being written) — where Kotlin bundles "drop the oldest on overflow" specifically into the single named `CONFLATED` constant.

## Receiving from a Channel

The same three reading styles from Kotlin's `ReceiveChannel` carry over directly.

*Reading from a Channel — the same three approaches as Kotlin*

```csharp
// 1. ReadAsync() -- suspends until a value is available (throws if completed+empty)
var value = await channel.Reader.ReadAsync();

// 2. TryRead() -- non-suspending, returns false if nothing is available right now
if (channel.Reader.TryRead(out var item)) { /* ... */ }

// 3. await foreach via ReadAllAsync() -- iterates until the channel completes
await foreach (var v in channel.Reader.ReadAllAsync())
{
    Process(v);
}
```

```kotlin
val value = channel.receive()
val result = channel.receiveCatching()
for (item in channel) { process(item) }
```

## Fan-Out and Fan-In — Same Patterns, Same Guarantees

A single `Channel<T>`'s reader can be consumed by multiple concurrent `Task`s, with each value delivered to exactly one consumer — the identical worker-pool pattern from Kotlin's Channels chapter.

*Fan-out — multiple workers pulling from one channel*

```csharp
var tasks = Channel.CreateUnbounded<WorkItem>();
// ... producer populates tasks.Writer ...

var workers = Enumerable.Range(0, 4).Select(id => Task.Run(async () =>
{
    await foreach (var task in tasks.Reader.ReadAllAsync())
    {
        Console.WriteLine($"Worker {id} processing {task}");
        ProcessTask(task);
    }
}));

await Task.WhenAll(workers);
```

Fan-in (multiple producers writing into one channel, merging their output) works the same way in reverse — several `Task`s calling `WriteAsync` on the same `ChannelWriter<T>` concurrently, exactly as several Kotlin coroutines can `send` into the same channel.

## Closing and Completion

A channel is closed by calling `Writer.Complete()` — the direct parallel to Kotlin's `channel.close()`. Once completed and drained, `Reader.ReadAsync()` throws a `ChannelClosedException`, or `ReadAllAsync()`'s `await foreach` simply exits cleanly — matching Kotlin's `ClosedReceiveChannelException`/clean for-loop exit distinction exactly.

*Completing a channel — same rule as Kotlin's "always close" discipline*

```csharp
var ch = Channel.CreateBounded<int>(5);

_ = Task.Run(async () =>
{
    for (int i = 1; i <= 5; i++) await ch.Writer.WriteAsync(i);
    ch.Writer.Complete();          // signal: no more writes
});

await foreach (var x in ch.Reader.ReadAllAsync())
{
    Console.WriteLine(x);           // 1 2 3 4 5 -- then loop exits cleanly
}
```

> **Key Insight:**
>
> The same key rule from the Kotlin guide applies unchanged: always call `Writer.Complete()` when the producer finishes. An incomplete channel leaves any consumer awaiting `ReadAsync()` (or iterating `ReadAllAsync()`) suspended forever, waiting for a value that will never arrive — the exact same hang Kotlin's guide warns about for an unclosed `Channel`.

## Channel vs Async Stream — When to Use Which

| Concern | `Channel<T>` | `IAsyncEnumerable<T>` |
| --- | --- | --- |
| Hot / Cold | Hot — active by default | Cold — lazy on iteration |
| Operators | Minimal (no built-in Select/Where) | LINQ-style, with the `System.Linq.Async` package |
| Multiple consumers | Built-in fan-out | Not really applicable — cold streams don't share a run |
| Back-pressure | `BoundedChannelOptions.FullMode` | Naturally paced by the consumer's iteration speed |
| Best use | Task-to-Task communication, pipelines, worker pools | Data sequences, paged/streamed results |

---

← [Previous: Async Streams](../04-async-streams/) · [↑ Chapter Index](../)
