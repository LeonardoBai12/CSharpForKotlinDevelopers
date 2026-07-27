---
layout: default
title: "Engine Internals"
parent: "Unity Security & Engine Internals"
nav_order: 2
---

*IL2CPP ahead-of-time compilation, the Burst compiler, and the DOTS/ECS model, as Unity's parallel to Android OS internals*

The Kotlin guide's Android OS Internals chapter goes underneath the app-development APIs into the Linux kernel, Zygote, and IPC mechanisms — the machinery Android itself runs on. This section is the Unity equivalent: the engine-level machinery underneath everyday `MonoBehaviour` code, most of which — unlike the Android kernel internals — you can actually opt into for real, measurable performance wins on your own game code.

## Unity's Garbage Collector — Boehm-Demers-Weiser, Not the CLR's Own

This is a fact worth getting precisely right, because it's a genuine, non-obvious divergence from what the [Garbage Collection](../../../part-1-language-data-structures/chapter-05-garbage-collection/) chapter describes for plain C#/.NET: **Unity's managed heap does not use the CLR's own generational garbage collector at all.** It uses the **Boehm-Demers-Weiser (BDW) garbage collector**, a conservative, non-generational, non-moving collector — a fundamentally different implementation from the generational GC described earlier in this guide.

By default, Unity runs the Boehm GC in **incremental mode**: rather than stopping the whole application for one long collection pass, it spreads the collection workload over multiple frames, trading a slightly higher total GC cost for much shorter per-frame interruptions — the practical, frame-budget-aware compromise that matters enormously for a real-time application. Non-incremental mode still exists (a single "stop the world" pause) and is configurable via `GarbageCollector.GCMode`.

| | .NET/CLR's own GC (Part I) | Unity's default GC |
| --- | --- | --- |
| Algorithm | Generational, tracing | Boehm-Demers-Weiser — conservative, non-generational |
| Collection style | Generational (Gen 0/1/2) | Single heap; **incremental** mode spreads work over frames |
| Moves/compacts objects | Yes | No — Boehm GC is non-moving |

> **Key Insight:**
>
> Because Unity's GC is non-generational, the "most objects die young, so collect the young generation cheaply and often" optimization the Kotlin guide's GC chapter describes for the JVM (and that this guide's own [Garbage Collection](../../../part-1-language-data-structures/chapter-05-garbage-collection/) chapter describes for the CLR) **does not apply the same way inside Unity**. This makes the "avoid allocating in `Update()`/hot paths" advice from both this guide's Part I and the Kotlin guide's GC chapter even more load-bearing in Unity specifically than in either plain .NET or JVM/ART code — there's no generational fast path quietly absorbing your churn of short-lived objects.

## IL2CPP, Revisited — the AOT Layer Underneath Everything

[The Compilation Pipeline](../../chapter-11-compilation-pipeline/) covered IL2CPP's build-time transpilation to C++; the internals-relevant detail here is what that buys you at runtime: no JIT compiler running alongside your game, no runtime code-generation capability at all on platforms that forbid it (iOS, consoles, WebGL), and — because of that missing JIT — reflection-heavy or `Emit`-based code (dynamically generating IL at runtime, a technique some serialization/DI libraries use) simply cannot work under IL2CPP the way it might under Mono or a desktop .NET runtime, regardless of stripping settings.

## The Burst Compiler — an Opt-In AOT Path With No Kotlin/JVM Equivalent

**Burst** is a separate, opt-in compiler (not a scripting backend choice like Mono/IL2CPP, but a package you apply selectively to specific methods) that compiles a *restricted subset* of C# directly to highly optimized native machine code, using the industry-standard LLVM compiler infrastructure — the same backend technology used by Clang and Rust's compiler. Applied to the right kind of code (tight numerical loops with no managed allocations, no reference types, no exceptions), Burst-compiled code can run dramatically faster — real-world reports of over 100x speedups on suitable workloads are not unusual — than the same logic run as ordinary managed C#. There is no Kotlin/JVM equivalent whatsoever: neither Kotlin nor the JVM has an opt-in path to LLVM-grade native compilation for hand-picked hot methods.

*Marking a method for Burst compilation — an entirely new tool, no Kotlin parallel*

```csharp
[BurstCompile]
public struct VelocityJob : IJobParallelFor
{
    public NativeArray<Vector3> Positions;
    [ReadOnly] public NativeArray<Vector3> Velocities;
    public float DeltaTime;

    public void Execute(int i)
    {
        Positions[i] += Velocities[i] * DeltaTime;
    }
}
```

Burst's restrictions are the trade-off: no garbage-collected reference types inside a Burst-compiled method, no managed exceptions, data passed through special unmanaged `NativeArray<T>` containers rather than ordinary `List<T>`/arrays of reference types — a real constraint with no equivalent in everyday Kotlin, where you never have to "downgrade" to a restricted dialect of the language to unlock a compilation fast path.

## The C# Job System — Safe Multithreading With No Manual Lock/Mutex Discipline

The **C# Job System** lets you express work as small, schedulable `IJob`/`IJobParallelFor` units the engine distributes across worker threads — covered in depth, with the direct comparison to raw multithreading, in [Background Work in Unity](../../chapter-16-background-work/02-job-system/). The internals-relevant point here: the Job System's safety comes from a built-in dependency and data-access tracking system that statically prevents two scheduled jobs from touching the same data unsafely — a structurally different safety story from the manual `SemaphoreSlim`/`lock`-based discipline covered in [Part III](../../../part-3-async-csharp/chapter-10-async-await/03-cancellation-exceptions/), where correctness depends on the developer remembering to guard shared state by hand.

## DOTS and ECS — a Different Architectural Model Entirely

**DOTS** (Data-Oriented Technology Stack) is Unity's umbrella term for ECS, the Job System, and Burst used together, and **ECS** (Entity Component System) is the architectural paradigm underneath it: rather than the GameObject/Component model from [Core Engine Components](../../chapter-12-unity-lifecycle/02-core-components/) — objects that own their own behaviour — ECS separates **entities** (just IDs), **components** (pure data, no behaviour attached), and **systems** (the code that operates over all entities with matching components, in tight, cache-friendly, batch-processed loops). This is a genuinely different way of structuring a codebase from anything in this guide's OOP-centric [Part I](../../../part-1-language-data-structures/chapter-02-oop-foundations/) — data and behaviour are deliberately separated rather than bundled into an object, specifically to maximize cache locality and enable the Job System/Burst to parallelize and vectorize the resulting tight loops.

> **Interview Tip:**
>
> DOTS/ECS is opt-in and coexists with ordinary GameObject-based code (Unity supports "hybrid" approaches bridging the two) — it is not a wholesale replacement you're required to adopt, and most small-to-medium projects never need it. If asked when to reach for it, the honest framing is: when profiling has shown that ordinary GameObject/MonoBehaviour overhead (component lookups, cache-unfriendly memory layout) is the actual bottleneck at very large object counts (thousands of simultaneously-simulated entities) — the same "measure before you optimize" discipline [Part II](../../../part-2-performance-concurrency/chapter-07-algorithm-analysis-big-o/03-practical-analysis/) argues for generally, applied to Unity's own architectural extremes.

---

← [Previous: Security Fundamentals](../01-security-fundamentals/) · [↑ Chapter Index](../)
