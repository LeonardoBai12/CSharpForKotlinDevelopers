---
layout: default
title: "The Job System & Burst"
parent: "Background Work in Unity"
nav_order: 2
---

*Unity's C# Job System and multithreading model, as the parallel to Android's Services/threading primitives*

Android gives you several distinct tools for background/concurrent work depending on the shape of the problem — `Service`s for long-running background work, raw `Thread`/`Executor`s for manual concurrency, coroutines for structured async work. Unity's **Job System** is a purpose-built answer to one specific slice of that space: safely parallelizing CPU-bound work across multiple cores, with compile-time-enforced safety guarantees that raw threading doesn't give you in either ecosystem.

## Why Not Just Use Raw Threads?

Nothing stops you from spinning up a plain `System.Threading.Thread` in Unity the same way you could in any C# code — but doing so bypasses Unity's engine-level safety net entirely, and almost all Unity engine APIs are **not thread-safe and must be called from the main thread** (a constraint flagged already in [Concurrent Collections](../../../part-2-performance-concurrency/chapter-08-concurrent-collections/), and stricter than anything in Android's threading model, where at least reading most objects off the main thread is often fine even if mutating UI isn't). The Job System exists specifically to give you real multithreaded performance without that manual, error-prone "which of these hundred engine calls am I allowed to make off the main thread" bookkeeping.

## IJob and IJobParallelFor — Structured Units of Work

A **Job** is a small, self-contained struct implementing `IJob` (a single unit of work) or `IJobParallelFor` (the same operation applied independently across a range of indices — Unity's structured parallel-for). You schedule it, and the engine's own job scheduler distributes it across worker threads, sized to the machine's actual core count.

*A parallel job — the engine distributes this across worker threads for you*

```csharp
public struct VelocityJob : IJobParallelFor
{
    public NativeArray<Vector3> Positions;
    [ReadOnly] public NativeArray<Vector3> Velocities;
    public float DeltaTime;

    public void Execute(int index)
    {
        Positions[index] += Velocities[index] * DeltaTime;
    }
}

void Update()
{
    var job = new VelocityJob
    {
        Positions = _positions,
        Velocities = _velocities,
        DeltaTime = Time.deltaTime
    };
    JobHandle handle = job.Schedule(_positions.Length, batchSize: 64);
    handle.Complete();   // wait for the job to finish -- blocking, so schedule it early in the frame
}
```

## NativeArray&lt;T&gt; — Unmanaged Memory, No GC Involvement at All

Jobs operate on `NativeArray<T>` and related "native container" types rather than ordinary managed arrays or `List<T>` — these are backed by **unmanaged memory you must manually allocate and dispose** (implementing `IDisposable`, tying directly back into the [Garbage Collection](../../../part-1-language-data-structures/chapter-05-garbage-collection/) chapter's `using`/`Dispose` discussion, though here disposal is mandatory for correctness, not just good hygiene — a leaked `NativeArray` triggers an editor error, not a silent leak). This sidesteps Unity's Boehm-GC-based managed heap (covered in [Engine Internals](../../chapter-15-security-internals/02-engine-internals/)) entirely for the data a job touches, which is precisely why job-based code can sustain much higher allocation-free throughput than equivalent managed-array code.

*NativeArray requires manual disposal — mandatory, not just good practice*

```csharp
var positions = new NativeArray<Vector3>(1000, Allocator.TempJob);
try
{
    // ... schedule and complete jobs using 'positions' ...
}
finally
{
    positions.Dispose();   // mandatory -- an undisposed NativeArray raises an editor error
}
```

## The Safety System — Compile-Time-Adjacent Data Race Prevention

This is the Job System's real headline feature, and it has no equivalent in either Android's threading tools or Kotlin's coroutine model: Unity's **job safety system** statically tracks which `NativeArray`s each scheduled job reads from and writes to, and throws an immediate, clear editor error if you schedule two jobs that would race on the same data without a declared dependency between them — turning what would otherwise be a silent, intermittent data race (the exact "corrupts silently, no exception thrown" failure mode the [Concurrent Collections](../../../part-2-performance-concurrency/chapter-08-concurrent-collections/) chapter describes for a plain `Dictionary`) into a loud, immediate, catchable error during development.

> **Key Insight:**
>
> This inverts the usual trade-off between safety and manual effort. Kotlin's `Mutex`/C#'s `SemaphoreSlim` (covered in [Part III](../../../part-3-async-csharp/chapter-10-async-await/03-cancellation-exceptions/)) both require *you* to remember to guard every access to shared state — the compiler can't help you if you forget. The Job System's safety checks are enforced by the engine itself, at schedule time, specifically because jobs declare their data dependencies up front (which `NativeArray`s they touch, and how) rather than reaching for arbitrary shared mutable state the way a raw thread or a `Task` freely can.

## JobHandle Dependencies — Composing Jobs Without Manual Locking

Jobs can depend on other jobs' completion via `JobHandle.Combine`/passing a handle into `.Schedule(dependency)`, letting the scheduler build a dependency graph and run independent jobs in parallel while respecting real data dependencies — a structured alternative to the Kotlin guide's `Job`/`SupervisorJob` parent-child hierarchy, though built around data dependencies between discrete units of work rather than around a coroutine scope's lifecycle.

## When to Reach for the Job System vs Plain async/await

| Need | Reach for |
| --- | --- |
| Genuine CPU-parallel work over large data sets (physics, pathfinding batches, procedural generation) | Job System (+ Burst, from [Engine Internals](../../chapter-15-security-internals/02-engine-internals/), for maximum throughput) |
| I/O-bound work (network calls, file access) | `async`/`await` + `Task`, exactly as in [Part III](../../../part-3-async-csharp/chapter-10-async-await/) |
| Frame-paced, engine-API-touching work (animations, waiting on gameplay conditions) | Unity Coroutines, from [Coroutines vs Async/Await](../01-coroutines-vs-async/) |
| Simple background computation, no massive parallel data set | `Task.Run` |

> **Interview Tip:**
>
> If asked to justify reaching for the Job System over plain `Task.Run`-based parallelism, the precise answer centers on **structured, statically-checked data-race safety at scale** — the Job System is built for scheduling potentially thousands of small, independent units of work per frame with compiler/runtime-enforced guarantees that they don't race, which is a fundamentally different design point from `Task.Run`'s "run this one arbitrary chunk of work on the thread pool" generality.

---

← [Previous: Coroutines vs Async/Await](../01-coroutines-vs-async/) · [↑ Chapter Index](../)
