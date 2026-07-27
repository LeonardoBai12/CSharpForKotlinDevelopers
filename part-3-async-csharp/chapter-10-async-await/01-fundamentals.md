---
layout: default
title: "Fundamentals"
parent: "Async & Await"
nav_order: 1
---

*Task and Task&lt;T&gt;, the async/await keywords, and the classic "asynchronous breakfast" analogy for why blocking a thread is wasteful — the direct parallel to Kotlin's suspend functions*

Coroutines are Kotlin's answer to asynchronous programming; `Task`-based async/await is C#'s. The concepts map closely enough that most of what the Kotlin guide's coroutines chapter teaches transfers directly — suspension without blocking, structured composition, cancellation, cold vs hot streams. This chapter builds the C# side up from the same first principles, always naming the Kotlin construct each piece replaces.

## What Is a Task?

A `Task` (or `Task<TResult>` for one that produces a value) represents an in-progress or completed asynchronous operation — the direct structural parallel to Kotlin's `Job` (fire-and-forget) and `Deferred<T>` (produces a value). Just as `launch` returns a `Job` and `async` returns a `Deferred<T>`, calling an `async Task` method returns a `Task`, and calling an `async Task<T>` method returns a `Task<T>`.

| Kotlin | C# |
| --- | --- |
| `Job` (from `launch`) | `Task` |
| `Deferred<T>` (from `async`) | `Task<T>` |
| `suspend fun` | `async Task`/`async Task<T>` method |
| `await()` on a `Deferred` | `await` on a `Task<T>` |
| `delay(ms)` | `await Task.Delay(ms)` |

## The async/await Keywords — Same Job as suspend, Different Marking

Kotlin marks a suspendable function with the `suspend` modifier; C# marks one with the `async` modifier on the method **and** the `await` keyword at each point inside it where you actually suspend. This is a real, if small, mechanical difference: in Kotlin, `suspend` alone is enough — every call to another `suspend` function is implicitly a suspension point. In C#, `async` only enables the use of `await` inside that method; you must write `await` explicitly at every single point you want to suspend, or the call just runs synchronously and blocks.

*async/await vs suspend — marking suspension points*

```csharp
public async Task<Data> LoadDataAsync()
{
    await Task.Delay(1000);   // explicit await -- this IS the suspension point
    return _data;
}
```

```kotlin
suspend fun loadData(): Data {
    delay(1000)        // no separate keyword needed at the call site
    return data
}
```

> **Interview Tip:**
>
> A method marked `async` with no `await` inside it compiles — with a compiler warning — and simply runs to completion synchronously, wrapped in a completed `Task`. This is a common beginner mistake with no exact Kotlin parallel, since Kotlin's `suspend` doesn't have an equivalent "did I forget the keyword" failure mode — a `suspend fun` that never actually calls another suspend function just... doesn't suspend, silently, with no warning either. C#'s warning is actually the more helpful behavior here.

## The Breakfast Analogy — Why Blocking Wastes a Thread

Microsoft's own canonical explanation of async/await uses making breakfast as the analogy, and it maps directly onto why Kotlin nudges you toward `delay()` over `Thread.sleep()`: cooking eggs, hash browns, and toast **asynchronously** doesn't require multiple cooks (multiple threads) — one person can start the eggs, then turn to the hash browns while the eggs cook unattended, then start the toast while both are going. That's asynchrony without parallelism: work overlaps in time even though a single "worker" (thread) handles it, exactly as one coroutine dispatcher thread can service thousands of suspended coroutines.

*Synchronous ("blocking") breakfast — each step waits for the previous to fully finish*

```csharp
static void Main()
{
    Coffee cup = PourCoffee();
    Egg eggs = FryEggs(2);              // blocks until eggs are done
    HashBrown hashBrown = FryHashBrowns(3);  // blocks until done
    Toast toast = ToastBread(2);         // blocks until done
    // Total time: sum of every step -- about 30 minutes
}
```

*The first async step — non-blocking, but still sequential*

```csharp
static async Task Main()
{
    Coffee cup = PourCoffee();
    Egg eggs = await FryEggsAsync(2);              // doesn't block the thread while waiting...
    HashBrown hashBrown = await FryHashBrownsAsync(3);  // ...but still waits before starting the next
    Toast toast = await ToastBreadAsync(2);
    // Same total time as before -- we haven't started anything concurrently yet
}
```

```kotlin
// The direct Kotlin parallel: suspend without concurrency gains anything yet
suspend fun makeBreakfast() {
    val eggs = fryEggs(2)          // suspends, doesn't block, but still sequential
    val hashBrown = fryHashBrowns(3)
    val toast = toastBread(2)
}
```

> **Key Insight:**
>
> This is the exact same lesson the Kotlin guide teaches with `Thread.sleep()` vs `delay()`: `await`-ing a `Task` releases the calling thread to do other work while that `Task` is in progress, precisely as `delay()` suspends a coroutine and frees its thread. Blocking synchronously on an async operation (calling `.Result` or `.Wait()` on a `Task` instead of `await`-ing it) is C#'s equivalent of calling `Thread.sleep()` where `delay()` was available — it works, but it wastes a thread that could have been servicing other work, and on a UI thread it freezes the app exactly as blocking Kotlin's `Dispatchers.Main` does.

## How async Actually Works — a State Machine, Just Like suspend

This is worth knowing precisely, because the mechanism is genuinely almost identical to what the Kotlin guide's Fundamentals chapter explains about `suspend`'s compiler transformation. An `async` method is rewritten by the C# compiler into a **state machine** — a hidden struct or class implementing `IAsyncStateMachine`, with a `MoveNext()` method and a numbered `state` field, tracking exactly which `await` the method is currently resting at and holding every local variable that must survive across an `await`. This is structurally the same idea as Kotlin's `Continuation`-based CPS transformation of a `suspend fun`, down to the "numbered state + captured locals" shape — the two ecosystems arrived at nearly the same compiler technique independently.

*What you write vs. (conceptually) what the compiler generates*

```csharp
// What you write:
public async Task<User> LoadUserAsync(string id)
{
    var token = await FetchTokenAsync();        // suspension point 1
    var user = await FetchUserAsync(id, token);  // suspension point 2
    return user;
}

// What the compiler generates (conceptually) -- a state machine, same shape
// as the Continuation-based state machine the Kotlin guide shows for `suspend`:
//   - a numbered `state` field marking which await we're resting at
//   - fields holding every local that must survive across an await (token, id)
//   - a MoveNext() method that resumes from `state` and drives the CLR's
//     TaskAwaiter to schedule the continuation when the awaited Task completes
```

| | Kotlin `suspend` | C# `async` |
| --- | --- | --- |
| Compiler transformation | Continuation-Passing Style (CPS) | State machine (`IAsyncStateMachine`) |
| What gets generated | A `Continuation`-backed state machine class | A compiler-generated struct/class implementing `MoveNext()` |
| What's stored across suspension | Locals live in the state machine object | Locals live in the state machine object |
| Underlying mechanism at a suspend point | Returns `COROUTINE_SUSPENDED`, thread released | Registers a continuation callback on the `Task`, thread released |
| Does each suspension allocate? | Yes — a small `Continuation` object | Usually yes — though the runtime aggressively optimizes common cases |

## async void — the one genuinely dangerous form, no Kotlin equivalent

C# allows a third async return shape beyond `Task`/`Task<T>`: **`async void`**. It exists for exactly one legitimate purpose — event handlers, which must return `void` to match a delegate signature UI frameworks expect — and it should never be used anywhere else. An `async void` method's exceptions **cannot be caught by the caller** (there's no `Task` to `await` and observe a fault on); an unhandled exception inside one crashes the process instead of propagating to a `catch` block the way every other exception does. Kotlin has no equivalent trap: every coroutine builder (`launch`, `async`) returns a real `Job`/`Deferred` you can hold onto, so there's no "fire into the void with no way to observe failure" shape built into the language the way `async void` is in C#.

*async void — the one shape to avoid outside event handlers*

```csharp
async void RiskyFireAndForget()   // DON'T -- exceptions here crash the process
{
    await Task.Delay(1000);
    throw new Exception("nobody can catch this");
}

async Task SaferFireAndForget()   // DO -- caller CAN await and catch
{
    await Task.Delay(1000);
    throw new Exception("this one propagates normally");
}
```

> **Interview Tip:**
>
> If asked "what's the difference between `async Task` and `async void`," the correct, complete answer is: `async void` exists only for UI event handlers, its exceptions cannot be caught by the caller and will crash the app if unhandled, and it can't be `await`-ed at all since there's no `Task` object to await. Kotlin's coroutine builders have no equivalent unsafe shape — this is a real capability gap in the other direction, where Kotlin's design is actually the safer default.

---

[↑ Chapter Index](../) · [Next: Task Composition →](../02-task-composition/)
