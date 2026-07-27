---
layout: home
title: "C# for Kotlin Devs"
nav_order: 1
---

A companion reference for porting Kotlin/Android knowledge to C# — language foundations, performance, concurrency, the Unity application layer, architecture, testing, and tooling, written so that every C# idiom is introduced *as a parallel to the Kotlin concept you already know*.

📦 **GitHub repository:** [github.com/LeonardoBai12/CSharpForKotlinDevelopers](https://github.com/LeonardoBai12/CSharpForKotlinDevelopers)

## About

Hi, I'm **Leonardo Bai**, an Android engineer from Brazil.

I maintain [**Advanced Kotlin & Android Engineering**](https://leonardobai12.github.io/AdvancedKotlinAndroidEngineering/), a deep-dive reference covering the Kotlin language, data structures, concurrency, the Android application layer, architecture, testing, and tooling — built over years as my personal Knowledge Portfolio, the concept David Thomas and Andrew Hunt introduce in *The Pragmatic Programmer*.

This guide is that project's younger sibling. I'm learning C# — mainly to build games with Unity — and rather than take notes that only I could read later, I decided to write them the same way I wrote the Kotlin guide: structured, thorough, and public. The two guides share a spine on purpose. If you already know Kotlin (or came here from the Kotlin guide), you should be able to open any chapter here and immediately see *"oh, this is just `X` with different syntax"* — and, just as importantly, see the handful of places where that mapping breaks down and C# does something Kotlin simply doesn't (or vice versa).

This is not a from-scratch C# tutorial. It assumes the reader already thinks like a programmer and specifically like a Kotlin/Android programmer — every chapter's job is to translate, not to re-teach programming from zero.

If you're building your own knowledge portfolio and coming from the JVM/Android world, I hope this saves you some of the friction I hit along the way.

---

## Kotlin ↔ C# at a glance

A quick map of how core Kotlin concepts land in C#, used throughout the guide and expanded on in the relevant chapter. Where a construct exists on only one side, that's called out explicitly — it's not a gap in the guide, it's a real difference between the languages.

| Kotlin | C# | Notes |
| --- | --- | --- |
| `class` | `class` | Both reference types; see [OOP Foundations](part-1-language-data-structures/chapter-02-oop-foundations/) |
| `data class` | `record` / `record struct` | C#'s `record` is the closer match (value equality, `with`-copy), but records can be classes *or* structs — see [Class Types](part-1-language-data-structures/chapter-03-idiomatic-csharp/01-class-types/) |
| — (no direct equivalent) | `struct` | Value type with no Kotlin analogue — stack-allocated (typically), copied by value. Covered in [Memory & Hashing](part-1-language-data-structures/chapter-04-memory-hashing/) and [Class Types](part-1-language-data-structures/chapter-03-idiomatic-csharp/01-class-types/) |
| `sealed class`/`sealed interface` | `abstract class` + exhaustive `switch` pattern matching | C# has no direct `sealed class` hierarchy-with-exhaustiveness-checking equivalent, but pattern matching over type hierarchies gets close |
| `object` (singleton) | `static class` / Singleton pattern | No language-level singleton keyword in C#; see [Singleton pattern](part-5-design-architecture/chapter-19-design-patterns-architecture/01-creational-patterns/) |
| `companion object` | `static` members | C# has no nested companion; statics live directly on the type |
| Extension functions | Extension methods | Near 1:1 — see [Functions & Extensions](part-1-language-data-structures/chapter-03-idiomatic-csharp/02-functions-extensions/) |
| Scope functions (`let`, `apply`, `run`, `also`, `with`) | — (no direct equivalent) | C# leans on plain statements, object initializers, and LINQ instead |
| `by` delegation | — (no direct equivalent) | Manual interface forwarding, or events'/properties' own delegation model |
| `suspend fun` / coroutines | `async`/`await` / `Task` | Conceptually close — see [Part III — Asynchronous C#](part-3-async-csharp/) |
| `Flow` | `IAsyncEnumerable<T>` | See [Async Streams](part-3-async-csharp/chapter-10-async-await/04-async-streams/) |
| `Channel` | `System.Threading.Channels` | See [Channels](part-3-async-csharp/chapter-10-async-await/05-channels/) |
| Sequences / collection operators | LINQ | See [LINQ, Sequences & Operations](part-1-language-data-structures/chapter-06-csharp-collections/02-linq-sequences-operations/) |
| `?.`, `?:`, `!!` | `?.`, `??`, `!` (null-forgiving) | Same intent, different operators — see [Language Features](part-1-language-data-structures/chapter-03-idiomatic-csharp/03-language-features/) |
| `when` | `switch` expression | See [Control Flow & Style](part-1-language-data-structures/chapter-01-csharp-foundations/03-control-flow-style/) |
| Getters/setters via naming convention | First-class `properties` | C# properties are a language construct, not a convention |

---

## References & Inspirations

* [Advanced Kotlin & Android Engineering](https://leonardobai12.github.io/AdvancedKotlinAndroidEngineering/) — this guide's sibling project, and the structural template it follows
* [C# Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/) — Microsoft Learn
* [Unity Documentation](https://docs.unity3d.com/) — Unity Technologies
* **Level up your code with design patterns and SOLID** — Unity Technologies e-book
* **The Pragmatic Programmer** — David Thomas & Andrew Hunt

---

## Built With

The site is built with [Jekyll](https://jekyllrb.com/) using the [just-the-docs](https://github.com/just-the-docs/just-the-docs) theme, hosted on GitHub Pages — the same stack as the Kotlin guide.

---

## Part I — C# Language & Data Structures

| Chapter | Topics |
| --- | --- |
| [1 · C# Foundations](part-1-language-data-structures/chapter-01-csharp-foundations/) | Algorithms, the CLR/JIT compilation model, data types, variables, operators, control flow |
| [2 · OOP Foundations](part-1-language-data-structures/chapter-02-oop-foundations/) | Encapsulation, inheritance, polymorphism, abstraction, dependency inversion |
| [3 · Idiomatic C#](part-1-language-data-structures/chapter-03-idiomatic-csharp/) | class/struct/record/interface, extension methods, pattern matching, LINQ |
| [4 · Memory & Hashing](part-1-language-data-structures/chapter-04-memory-hashing/) | Stack vs heap, value vs reference types, boxing, GetHashCode/Equals |
| [5 · Garbage Collection](part-1-language-data-structures/chapter-05-garbage-collection/) | .NET generational GC, IDisposable, Dispose pattern, DisposeAsync |
| [6 · C# Collections](part-1-language-data-structures/chapter-06-csharp-collections/) | List/Dictionary/HashSet, arrays, LINQ, tuples |

## Part II — Performance & Concurrency Theory

| Chapter | Topics |
| --- | --- |
| [7 · Algorithm Analysis & Big O](part-2-performance-concurrency/chapter-07-algorithm-analysis-big-o/) | Complexity classes, asymptotic analysis, O(1)–O(N!) |
| [8 · Concurrent Collections](part-2-performance-concurrency/chapter-08-concurrent-collections/) | ConcurrentDictionary, BlockingCollection, thread-safe collections |
| [9 · The N+1 Problem](part-2-performance-concurrency/chapter-09-n-plus-1-problem/) | Query batching, eager/lazy loading, EF Core relationship strategies |

## Part III — Asynchronous C#

| Chapter | Topics |
| --- | --- |
| [10 · Async & Await](part-3-async-csharp/chapter-10-async-await/) | Task fundamentals, composition, cancellation, exception handling, async streams, channels |

## Part IV — Unity Application Layer

| Chapter | Topics |
| --- | --- |
| [11 · The Compilation Pipeline](part-4-unity-application/chapter-11-compilation-pipeline/) | C# → CIL, Mono JIT vs IL2CPP AOT |
| [12 · Unity Lifecycle](part-4-unity-application/chapter-12-unity-lifecycle/) | MonoBehaviour lifecycle, GameObject/Component/Scene model |
| [13 · Unity UI & Data Binding](part-4-unity-application/chapter-13-unity-ui/) | UGUI, UI Toolkit, MVVM/MVP data binding |
| [14 · Scenes, Navigation & Addressables](part-4-unity-application/chapter-14-scenes-navigation/) | Scene loading, additive scenes, Addressables |
| [15 · Unity Security & Engine Internals](part-4-unity-application/chapter-15-security-internals/) | Anti-cheat, obfuscation, IL2CPP, Burst, DOTS/ECS |
| [16 · Background Work in Unity](part-4-unity-application/chapter-16-background-work/) | Coroutines vs async/await, the Job System |

## Part V — Design & Architecture

| Chapter | Topics |
| --- | --- |
| [17 · Project & Assembly Structure](part-5-design-architecture/chapter-17-project-assembly-structure/) | .sln/.csproj, NuGet, Unity Assembly Definitions |
| [18 · SOLID Principles](part-5-design-architecture/chapter-18-solid-principles/) | SRP, OCP, LSP, ISP, DIP — with Unity/C# examples |
| [19 · Design Patterns & Architecture](part-5-design-architecture/chapter-19-design-patterns-architecture/) | Factory, Object Pool, Singleton, Command, State, Observer, Strategy, Flyweight, Dirty Flag, MVP, MVVM |
| [20 · Testing](part-5-design-architecture/chapter-20-testing/) | NUnit, Unity Test Framework, play-mode tests |

## Appendices

| | Topics |
| --- | --- |
| [Appendix A · Profiling & Diagnostics](appendices/appendix-a-profiling-diagnostics/) | Visual Studio Diagnostic Tools, dotMemory/dotTrace, Unity Profiler |
