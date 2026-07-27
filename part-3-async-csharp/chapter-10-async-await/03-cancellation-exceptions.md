---
layout: default
title: "Cancellation & Exceptions"
parent: "Async & Await"
nav_order: 3
---

*CancellationToken and cooperative cancellation, exception propagation through Task, and how this compares with structured concurrency and cancellation in Kotlin coroutines*

## Cooperative Cancellation — Same Philosophy, an Explicit Token Instead of Ambient State

Cancellation in .NET is **cooperative**, exactly as in Kotlin coroutines: nothing forcibly kills a running `Task`; code must check whether cancellation was requested and stop itself. The mechanical difference is what gets checked. Kotlin threads cancellation *implicitly* through the coroutine's own `Job`/`isActive` — any `suspend` function can query it because it's ambient, part of the coroutine's context. C# has no ambient cancellation signal at all — you must explicitly create a **`CancellationToken`** and thread it as a parameter through every method that needs to observe it.

| Kotlin | C# | Behaviour |
| --- | --- | --- |
| `isActive` | `token.IsCancellationRequested` | Boolean check, no exception |
| `ensureActive()` | `token.ThrowIfCancellationRequested()` | Throws if cancellation was requested |
| `yield()` | (no exact equivalent) | Kotlin's `yield()` both checks cancellation *and* yields the thread to other coroutines — C# has no single call doing both |
| Ambient (via coroutine `Job`) | Explicit `CancellationToken` parameter | Must be passed manually through every method |

*Threading a CancellationToken through — the explicit parameter Kotlin doesn't need*

```csharp
public async Task ProcessAllAsync(IEnumerable<Item> items, CancellationToken token)
{
    foreach (var item in items)
    {
        token.ThrowIfCancellationRequested();   // fast-failure, like ensureActive()
        await ProcessAsync(item, token);         // token passed onward, explicitly
    }
}
```

```kotlin
// Kotlin: cancellation is ambient -- no token parameter needed anywhere
suspend fun processAll(items: List<Item>) {
    for (item in items) {
        ensureActive()          // checks the CURRENT coroutine's Job implicitly
        process(item)           // no token to pass -- suspend functions share ambient scope
    }
}
```

> **Key Insight:**
>
> This explicit-token-vs-ambient-scope difference is the single biggest structural divergence between the two cancellation models, and it has a real consequence: in C#, **forgetting to pass the `CancellationToken` parameter down into a nested async call means that call is simply not cancellable**, silently — the compiler won't warn you, and there's no ambient fallback the way Kotlin's coroutine context provides. Threading the token through every layer of a call chain is a discipline you have to maintain by hand.

## CancellationTokenSource — Where a Token Comes From

A `CancellationToken` itself is a read-only, inert value type — cancellation is *requested* through the `CancellationTokenSource` that created it, which is the closer structural parallel to a Kotlin `Job` you call `.cancel()` on.

*CancellationTokenSource — requesting cancellation, and a timeout shortcut*

```csharp
var cts = new CancellationTokenSource();
var task = ProcessAllAsync(items, cts.Token);

cts.Cancel();   // requests cancellation -- the parallel to job.cancel()

// A built-in timeout shortcut, the direct parallel to withTimeout(ms) { }
using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
try
{
    await FetchFromSlowApiAsync(timeoutCts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Operation timed out");   // same outcome as Kotlin's TimeoutCancellationException
}
```

```kotlin
// Kotlin's withTimeout -- functionally the same shortcut
try {
    val result = withTimeout(5000) { fetchFromSlowApi() }
} catch (e: TimeoutCancellationException) {
    println("Operation timed out")
}
```

## Exception Handling — OperationCanceledException, and a Genuinely Simpler Story Than Kotlin's

When a `CancellationToken` is honored, the canceled operation throws an `OperationCanceledException` (specifically its subclass `TaskCanceledException`) — the direct parallel to Kotlin's `CancellationException`. Here C#'s story is arguably *simpler* than Kotlin's, because C# has no special "must always re-throw or you break the machinery" rule: cancellation exceptions propagate through `try`/`catch` exactly like any other exception, with no separate discipline to remember.

*Catching OperationCanceledException — no special re-throw rule required*

```csharp
try
{
    await DoWorkAsync(token);
}
catch (OperationCanceledException)
{
    Cleanup();
    // No requirement to re-throw here the way Kotlin insists on for
    // CancellationException -- catching and swallowing it is safe in C#,
    // because there's no ambient Job whose internal state you'd be corrupting.
}
catch (Exception ex)
{
    HandleError(ex);   // genuine errors, handled separately
}
```

```kotlin
// Kotlin: MUST re-throw CancellationException, or you break structured concurrency
try {
    doWork()
} catch (e: CancellationException) {
    cleanup()
    throw e             // mandatory -- swallowing this breaks the coroutine machinery
} catch (e: Exception) {
    handleError(e)
}
```

> **Interview Tip:**
>
> If asked to contrast the two models directly: Kotlin's `CancellationException` re-throw rule exists because coroutines use that specific exception type as part of how a parent `Job` propagates cancellation to its children — swallowing it silently breaks structured concurrency. C#'s cancellation model has no equivalent parent/child propagation baked into the exception itself; a `CancellationToken` is just a plain signal object, so catching and swallowing an `OperationCanceledException` has no hidden side effect on some ambient tree of related tasks. The trade-off: C# gives you a simpler exception story, in exchange for having no automatic structured-concurrency tree the way Kotlin's `CoroutineScope` hierarchy provides — see the callout below.

## AggregateException — Task's Exception-Bundling Quirk, No Kotlin Equivalent

When a `Task` faults, its exception is stored, not thrown immediately — and if you observe the fault through `.Result` or `.Wait()` (rather than `await`), it arrives wrapped in an **`AggregateException`**, since more than one exception could in principle have occurred (most visibly with `Task.WhenAll`, where multiple parallel tasks might each fault). `await`, notably, unwraps this for you automatically and re-throws just the first inner exception — which is precisely why idiomatic C# code that always uses `await` rarely has to deal with `AggregateException` directly at all.

*AggregateException — mostly hidden if you always await, visible if you don't*

```csharp
try
{
    await Task.WhenAll(task1, task2, task3);   // await unwraps -- you see ONE exception here
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);   // the first fault, not an AggregateException
}

// Only visible if you bypass await and use .Result or .Wait():
try
{
    Task.WhenAll(task1, task2, task3).Wait();
}
catch (AggregateException ex)
{
    foreach (var inner in ex.InnerExceptions) Console.WriteLine(inner.Message);
}
```

Kotlin has no equivalent of `AggregateException` because `awaitAll()` behaves like `await` here — it surfaces the first failure directly, and there's no non-`await` blocking equivalent commonly used in idiomatic Kotlin the way `.Result`/`.Wait()` still show up in older or interop-heavy C# code.

## SemaphoreSlim — the async-Aware Mutex

Kotlin's `Mutex`/`withLock { }` suspends (rather than blocks) while waiting for the lock, so it's safe to use inside a coroutine. C#'s built-in `lock` keyword **cannot** be used around an `await` at all — it's a compile error — precisely because `lock` is built on thread-blocking monitors, not on anything `await`-aware. The async-safe equivalent is **`SemaphoreSlim`**, used with `WaitAsync()`/`Release()`.

*SemaphoreSlim — the direct async-aware parallel to Mutex/withLock*

```csharp
private readonly SemaphoreSlim _gate = new(1, 1);   // 1 = mutual exclusion, like a Mutex

public async Task IncrementAsync()
{
    await _gate.WaitAsync();
    try
    {
        _sharedCounter++;   // only one caller at a time runs here
    }
    finally
    {
        _gate.Release();    // always released, even on exception
    }
}
```

```kotlin
val mutex = Mutex()

suspend fun increment() {
    mutex.withLock {
        sharedCounter++     // only one coroutine at a time runs here
    }   // lock released automatically, even on exception/cancellation
}
```

> **Key Insight:**
>
> `SemaphoreSlim(1, 1)` used this way is functionally identical to Kotlin's `Mutex` — both suspend the caller (rather than blocking a thread) while waiting, and both need explicit `try`/`finally` (or, for `Mutex`, the `withLock` helper that does it for you) to guarantee release. C# has no `withLock`-style helper built into `SemaphoreSlim` itself; you write the `try`/`finally` by hand every time, or wrap it in your own small helper if you use the pattern often.

## The Structured-Concurrency Gap — Worth Naming Directly

This is the most important honest gap in this whole section: **Kotlin's `CoroutineScope` tree (structured concurrency) has no built-in equivalent in plain C# `Task`s.** Cancelling a Kotlin `CoroutineScope` cancels every coroutine launched inside it, recursively, automatically — a parent-child tree the language and standard library maintain for you. Plain C# `Task`s have no such parent/child relationship at all: starting several tasks inside a method and cancelling "the operation" requires you to manually pass the *same* `CancellationToken` into every one of them yourself — there's no scope object that tracks and cancels its children as a unit the way `CoroutineScope.cancel()` does.

> **Interview Tip:**
>
> If asked "what's the C# equivalent of Kotlin's structured concurrency," the honest, correct answer is: there isn't a built-in one at the language level. The idiomatic mitigation is disciplined manual propagation — always accept and forward a `CancellationToken` parameter through every async method in a call chain, and consider a single shared `CancellationTokenSource` per logical "operation" (the rough parallel to one `CoroutineScope` per screen/ViewModel) that you explicitly dispose/cancel when that operation's owner goes away.

---

← [Previous: Task Composition](../02-task-composition/) · [↑ Chapter Index](../) · [Next: Async Streams →](../04-async-streams/)
