---
layout: default
title: "Coroutines vs Async/Await"
parent: "Background Work in Unity"
nav_order: 1
---

*Unity's IEnumerator-based coroutines versus C#'s native async/await, when to reach for each, and how this compares with WorkManager-style background work on Android*

Naming collision warning up front: **Unity's "coroutine" is not the same thing as Kotlin's coroutine**, despite the shared word. Kotlin coroutines are a general-purpose, `suspend`-based concurrency mechanism covered in [Part III](../../../part-3-async-csharp/chapter-10-async-await/) (well, its C# equivalent — `async`/`await` — is). Unity coroutines are an older, engine-specific, single-threaded mechanism for spreading work across multiple frames — closer in spirit to a hand-rolled state machine driven by the render loop than to anything suspend-based.

## Unity Coroutines — IEnumerator-Driven, Frame-Paced Work

A Unity coroutine is a method returning `IEnumerator`, started with `StartCoroutine`, that uses `yield return` to pause and resume across frames — but critically, **it never leaves the main thread**. It's a way to spread work across time (frames), not a way to run work in parallel.

*A Unity coroutine — pauses across frames, single-threaded throughout*

```csharp
IEnumerator FadeOut(SpriteRenderer sprite, float duration)
{
    float elapsed = 0f;
    var color = sprite.color;
    while (elapsed < duration)
    {
        elapsed += Time.deltaTime;
        color.a = Mathf.Lerp(1f, 0f, elapsed / duration);
        sprite.color = color;
        yield return null;   // pause here, resume next frame -- still on the main thread
    }
}

StartCoroutine(FadeOut(mySprite, 2f));
```

| Yield instruction | Behaviour |
| --- | --- |
| `yield return null` | Resume on the next frame |
| `yield return new WaitForSeconds(n)` | Resume after n seconds have elapsed |
| `yield return new WaitUntil(() => condition)` | Resume once the condition becomes true |
| `yield return StartCoroutine(other)` | Resume once the nested coroutine finishes |

## async/await — Real Concurrency, True Multithreading

C#'s native `async`/`await` (covered fully in [Part III](../../../part-3-async-csharp/chapter-10-async-await/)) is a different, more general tool: it can genuinely run work on a background thread (`Task.Run`, an awaited I/O operation), it composes with `Task.WhenAll`/`WhenAny`, it has a real `CancellationToken`-based cancellation model, and exceptions propagate through ordinary `try`/`catch` — none of which Unity's coroutine model provides natively.

| | Unity Coroutine | C# async/await |
| --- | --- | --- |
| Runs on a background thread? | Never — always the main thread | Yes, when the awaited work is genuinely async/threaded |
| Return type | `IEnumerator` | `Task` / `Task<T>` |
| Cancellation | Manual (`StopCoroutine`, or a bool flag you check yourself) | `CancellationToken` — structured, as in [Part III](../../../part-3-async-csharp/chapter-10-async-await/03-cancellation-exceptions/) |
| Exception handling | Historically awkward — a `yield return` inside a `try` block has restrictions | Ordinary `try`/`catch`, propagates naturally |
| Composability | Limited — nested `StartCoroutine` calls | Rich — `WhenAll`/`WhenAny`, full Task composition |
| Tied to a MonoBehaviour? | Yes — needs a running MonoBehaviour to host it, and stops if that object is destroyed/disabled | No — an `async Task` method is a plain method, independent of any GameObject |

> **Key Insight:**
>
> The deciding question is almost always "does this need to touch Unity's engine API mid-operation, or is it pure computation/I-O?" Engine-facing, frame-paced work (animating a value over several frames, waiting for a specific in-game condition) is squarely coroutine territory, because most Unity engine APIs are main-thread-only and coroutines never leave the main thread by construction. Genuine background work — a network call, a file read, a CPU-bound calculation you want off the main thread — is `async`/`await` territory, exactly as it would be in any other C# code, using `Task.Run` for CPU-bound work the same way [Part III](../../../part-3-async-csharp/chapter-10-async-await/02-task-composition/) describes.

## Both Compile to a State Machine — the Deep Parallel is Real, Just at a Different Layer

Both mechanisms are, mechanically, compiler-generated state machines: a C# iterator method (`yield return`, which is what makes a coroutine method legal) compiles to a hidden class implementing `IEnumerator`, tracking which `yield` it's paused at — structurally the same "numbered state + captured locals" shape [Async & Await Fundamentals](../../../part-3-async-csharp/chapter-10-async-await/01-fundamentals/) describes for `async` methods, and the same shape the Kotlin guide describes for `suspend fun`'s Continuation-based transformation. The difference is what drives resumption: Unity's own coroutine scheduler manually calls `MoveNext()` on your `IEnumerator` once per frame (or once the `yield`ed `WaitForSeconds`/condition is satisfied), entirely within the single-threaded frame loop; an `async` method's state machine resumes via the `Task`/thread-pool machinery covered in Part III, which can genuinely involve a different thread.

## Background Work — the Android WorkManager Parallel That Doesn't Quite Exist

This is worth naming honestly: Android's `WorkManager` solves a specific problem — guaranteed, deferrable, constraint-aware background work that survives process death and gets rescheduled by the OS as needed. **Unity has no direct equivalent of this at all.** A Unity game is, architecturally, a single running process with no OS-level "reschedule this work after the app was killed" contract the way Android's `WorkManager` provides — if the game process isn't running, nothing Unity-side is running either. The closest practical parallels are platform-specific (a mobile OS's own background-task APIs, accessed through native plugins rather than anything in Unity's own API surface) or, for anything that must survive across sessions, simply persisting work state to disk and resuming it the next time the game launches — a much more manual, application-level substitute for what `WorkManager` automates on Android.

---

[↑ Chapter Index](../) · [Next: The Job System & Burst →](../02-job-system/)
