---
layout: default
title: "Task Composition"
parent: "Async & Await"
nav_order: 2
---

*Starting tasks concurrently, Task.WhenAll/WhenAny, and composing async work — the parallel to Kotlin's coroutine builders (launch/async/withContext)*

## Starting Tasks Concurrently — the Same "Start Before You Await" Trick

Exactly like Kotlin's `async { }` builder, a C# `Task`-returning method **starts running the moment you call it** — `await` doesn't start the work, it only pauses *your* method until that already-running work finishes. This means the classic Kotlin optimization (start several `async { }` blocks first, `await()` them only once you actually need each result) has an identical C# shape.

*Sequential (slow) vs concurrent (fast) — the same trick as Kotlin's async/await pairing*

```csharp
// Sequential -- 2 seconds total: each await blocks starting the next
async Task LoadDataSequentialAsync()
{
    var user = await FetchUserAsync();    // 1 second
    var posts = await FetchPostsAsync();   // 1 second, starts only after user finishes
}

// Concurrent -- 1 second total: both start immediately, awaited only when needed
async Task LoadDataConcurrentAsync()
{
    Task<User> userTask = FetchUserAsync();     // starts immediately, NOT awaited yet
    Task<Post[]> postsTask = FetchPostsAsync();  // starts immediately too -- runs alongside
    var user = await userTask;                    // both already running
    var posts = await postsTask;
}
```

```kotlin
// The exact same trick in Kotlin, for comparison:
suspend fun loadDataParallel() {
    val userDeferred = async { fetchUser() }    // starts immediately
    val postsDeferred = async { fetchPosts() }  // starts immediately
    val user = userDeferred.await()
    val posts = postsDeferred.await()
}
```

## Task.WhenAll — the Direct Parallel to awaitAll()

`Task.WhenAll(...)` waits for every task in the list to complete, and is the direct equivalent of Kotlin's `awaitAll()` on a list of `Deferred`.

*Task.WhenAll — wait for everything, direct parallel to awaitAll()*

```csharp
var eggsTask = FryEggsAsync(2);
var hashBrownTask = FryHashBrownsAsync(3);
var toastTask = MakeToastWithButterAndJamAsync(2);

await Task.WhenAll(eggsTask, hashBrownTask, toastTask);
Console.WriteLine("Breakfast is ready!");

// Task.WhenAll<T> also has a result-returning overload:
var results = await Task.WhenAll(userTask, postsTask, followersTask);
```

```kotlin
val userDef = async { userApi.getUser(userId) }
val postsDef = async { postsApi.getPosts(userId) }
val followersDef = async { followersApi.getFollowers(userId) }
val (user, posts, followers) = awaitAll(userDef, postsDef, followersDef)
```

## Task.WhenAny — React to Whichever Finishes First

`Task.WhenAny(...)` completes as soon as **any** of its argument tasks completes — with a subtlety worth internalizing precisely: it returns a `Task<Task>`, a *wrapper* task whose result is the actual task that finished first. You then `await` that inner task a second time — both to retrieve its value/observe its exceptions, and because `WhenAny` itself never surfaces a fault from the tasks you passed it, only from the (essentially infallible) act of waiting for one of them to finish.

*Task.WhenAny — react to the first of several to finish*

```csharp
var breakfastTasks = new List<Task> { eggsTask, hashBrownTask, toastTask };
while (breakfastTasks.Count > 0)
{
    Task finishedTask = await Task.WhenAny(breakfastTasks);   // Task<Task> -- unwraps to the winner
    if (finishedTask == eggsTask) Console.WriteLine("Eggs are ready");
    else if (finishedTask == hashBrownTask) Console.WriteLine("Hash browns are ready");
    else if (finishedTask == toastTask) Console.WriteLine("Toast is ready");

    await finishedTask;   // await AGAIN -- surfaces the result/exception of the winner
    breakfastTasks.Remove(finishedTask);
}
```

Kotlin has no single built-in coroutine-builder equivalent of `Task.WhenAny` in the standard library the way it has `awaitAll()` for the "wait for everything" case — the closest Kotlin gets is `select { }` over multiple `Deferred`s' `onAwait` clauses, which is more explicit but structurally similar in intent.

## withContext / Task.Run — Offloading CPU-Bound Work

Kotlin's `withContext(Dispatchers.Default)` moves CPU-bound work onto a compute-oriented dispatcher and suspends the caller until it's done, then resumes back on the original context. C#'s closest equivalent is **`Task.Run(...)`**, which queues work to the thread pool and returns a `Task` you `await`.

*Task.Run — the parallel to withContext(Dispatchers.Default)*

```csharp
public async Task<Report> GenerateReportAsync()
{
    UpdateUi("Loading...");                       // on the calling (e.g. UI) thread
    var report = await Task.Run(() => ComputeHeavyReport());  // offloaded to the thread pool
    UpdateUi("Done");                              // back on the original context (see below)
    return report;
}
```

```kotlin
viewModelScope.launch {                    // on Main
    updateUi("Loading...")
    val report = withContext(Dispatchers.Default) {
        computeHeavyReport()                // offloaded to a compute dispatcher
    }
    updateUi("Done")                        // back on Main automatically
}
```

There's a real, non-cosmetic difference in exactly how "coming back to the original context" is guaranteed, which matters most in UI-framework code (WPF, WinForms, and — with caveats covered in [Part IV](../../../part-4-unity-application/)) — Unity does **not** use this mechanism at all for its main-thread marshaling): by default, `await` captures the current `SynchronizationContext` (or `TaskScheduler`) and uses it to resume the continuation on the "same place" execution resumed from — the direct structural parallel to Kotlin's dispatcher-aware `withContext` resuming on the original dispatcher. You can opt out of that capture with **`.ConfigureAwait(false)`**, telling the continuation it's fine to resume on any thread pool thread instead — a pure performance optimization for library/backend code that never needs to get back to a specific UI thread, with no real Kotlin coroutine parallel (Kotlin's dispatcher-switching is explicit at the call site via `withContext`, not an implicit ambient capture you opt out of).

*ConfigureAwait(false) — skip the "return to the original context" step*

```csharp
public async Task<Data> FetchDataAsync()
{
    // Library code with no UI to get back to -- avoid the SynchronizationContext
    // capture/restore overhead entirely.
    var response = await httpClient.GetAsync(url).ConfigureAwait(false);
    return await response.Content.ReadFromJsonAsync<Data>().ConfigureAwait(false);
}
```

> **Interview Tip:**
>
> `ConfigureAwait(false)` is idiomatic in library and backend (ASP.NET Core, which has no `SynchronizationContext` at all by default) code, and typically *omitted* in UI-facing code that genuinely needs to marshal back to the UI thread to touch UI elements after the `await`. If asked to explain it, the precise framing is: it doesn't change *what thread the code before the await ran on*; it changes whether the code *after* the await is guaranteed to resume on the original context or is free to resume on whatever thread pool thread happens to be available.

## Async/Await vs ContinueWith — Why async/await Won

Before `async`/`await` existed, C# composed asynchronous work with **`Task.ContinueWith`** — chaining a callback to run once a `Task` finishes. It still exists and is occasionally useful for low-level scheduling control, but chaining several steps with it nests badly, exactly the "callback pyramid" problem coroutines were built to solve on the Kotlin side.

*ContinueWith — the "callback pyramid" async/await replaced*

```csharp
static Task MakeBreakfastWithContinueWith() =>
    StartCookingEggsAsync()
        .ContinueWith(eggsTask =>
        {
            Console.WriteLine("Eggs ready, starting bacon...");
            return StartCookingBaconAsync();
        }).Unwrap()
        .ContinueWith(baconTask =>
        {
            Console.WriteLine("Bacon ready, starting toast...");
            return StartToastingBreadAsync();
        }).Unwrap();
```

*async/await — the same sequence, reading like synchronous code*

```csharp
static async Task MakeBreakfastWithAsyncAwaitAsync()
{
    var eggs = await StartCookingEggsAsync();
    Console.WriteLine("Eggs ready, starting bacon...");

    var bacon = await StartCookingBaconAsync();
    Console.WriteLine("Bacon ready, starting toast...");

    var toast = await StartToastingBreadAsync();
    Console.WriteLine("Toast ready!");
}
```

> **Key Insight:**
>
> This is, structurally, the exact same argument Kotlin makes for coroutines over raw callback-based async APIs (`Retrofit`'s old `Callback` interface, `AsyncTask`, manual `Handler`/`Executor` juggling) — sequential-looking code that actually runs asynchronously, with `try`/`catch` working naturally instead of requiring separate fault-handling paths per callback. The mechanism differs (`async`/`await` compiles to a state machine, not literally to nested `ContinueWith` calls) but the *reason* the ergonomic form won out is identical in both ecosystems: readability, maintainability, and natural exception propagation.

---

← [Previous: Fundamentals](../01-fundamentals/) · [↑ Chapter Index](../) · [Next: Cancellation & Exceptions →](../03-cancellation-exceptions/)
