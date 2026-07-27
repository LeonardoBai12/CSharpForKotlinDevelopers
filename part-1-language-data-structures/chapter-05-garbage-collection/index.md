---
layout: default
title: "Garbage Collection"
parent: "Part I — C# Language & Data Structures"
nav_order: 5
has_children: true
---

*.NET's generational garbage collector, IDisposable, the using statement and Dispose pattern, DisposeAsync, and how C#'s deterministic disposal differs from Kotlin's GC-only model on the JVM*

The .NET garbage collector and the JVM/ART garbage collector solve the identical problem the identical way — reachability tracing over generations — so almost everything in the Kotlin guide's GC chapter carries over unchanged. Where this chapter earns its own space is **cleanup**: C# has a language-level `using` statement with compiler-enforced deterministic disposal, a substantially stronger, first-class tool than Kotlin's library-level `use { }` function. This is the biggest single quality-of-life upgrade C# offers over Kotlin in this whole guide, so it gets the depth it deserves.

## Manual vs Automatic Memory Management — unchanged from Kotlin

Exactly as in Kotlin/Java, C#/.NET delegates memory management to a garbage collector: you allocate freely with `new`, and the CLR's GC frees what becomes unreachable. The same trade-off applies — safety and convenience over C/C++'s fine-grained manual control — and the same "why would you null out a reference" reasoning from the Kotlin guide holds without modification: nulling a reference in a long-lived owner (a singleton, a cache) helps the GC collect sooner; nulling an ordinary short-lived local is noise, since the GC reclaims it the moment it goes out of scope regardless.

## Reachability and Generational Collection — unchanged from Kotlin

The CLR's GC is a **tracing, generational collector**, structurally identical to the JVM's: it walks reachability from GC roots (static fields, active locals on the stack, running threads), reclaims anything unreachable, and — because most objects die young — divides the heap into generations (Gen 0, Gen 1, Gen 2 in .NET's naming, vs the JVM's young/old generation split). New objects start in Gen 0, collected frequently and cheaply; survivors get promoted to Gen 1, then Gen 2, collected progressively less often. Reference cycles are handled the same way in both runtimes too: because both use tracing (not reference counting), two objects that only reference each other but are unreachable from any root are still correctly collected together.

> **Interview Tip:**
>
> In Unity specifically, GC pauses matter even more than in typical Android/JVM work, because Unity historically used the Boehm GC (a non-generational, non-compacting collector) rather than the CLR's own generational GC — meaning GC pauses in Unity can be noticeably more disruptive to frame time than the equivalent pause on Android's ART. The practical defence is identical to the Kotlin guide's advice: allocate less in hot paths (`Update()`, per-frame code, tight loops), and prefer `struct`s (stack-allocated, not GC-tracked) over `class`es for small, frequently-created data — a lever C# gives you that Kotlin, with no user-declarable value types, simply doesn't.

## Memory Leaks Despite a GC — same shape, same culprits

A "leak" on the CLR means exactly what it means on the JVM: an object you no longer need that remains *reachable* from a GC root, so the collector is obliged to keep it. The classic culprits translate directly — a `static` field holding a `MonoBehaviour`/UI reference outlives the scene it belongs to; an event you subscribed to and never unsubscribed from keeps your subscriber alive for as long as the publisher lives (the C# parallel to "a registered listener never unregistered"); a long-lived `Task` or coroutine captures and outlives the objects it closed over.

*A leak: a static event subscription outliving its subscriber — the C#/Unity parallel to an unregistered listener*

```csharp
public static class GameEvents
{
    public static event Action<int>? ScoreChanged;   // static -- lives for the app's lifetime
    public static void RaiseScoreChanged(int score) => ScoreChanged?.Invoke(score);
}

public class ScoreLabel
{
    public ScoreLabel()
    {
        GameEvents.ScoreChanged += OnScoreChanged;   // subscribes...
    }
    // ...and never calls GameEvents.ScoreChanged -= OnScoreChanged;
    // The static event now holds a reference to this ScoreLabel FOREVER,
    // even after the screen that created it is gone. Same shape as a
    // Kotlin/Android listener registered and never unregistered.

    private void OnScoreChanged(int score) { /* ... */ }
}
```

## finalize() vs the C# Finalizer — deprecated on both sides, for the same reasons

C# has a direct structural equivalent of Kotlin/Java's `finalize()`: the **finalizer** (written as `~ClassName()`, syntactically resembling a C++ destructor but working nothing like one). Exactly like `finalize()`, it is called by the GC before reclaiming an object, and it has exactly the same well-documented problems the Kotlin guide already covers: **no guarantee it ever runs or when**, real **overhead on the GC** (a finalizable object needs an extra collection cycle — queued to a separate finalizer thread rather than reclaimed immediately), and the same **resurrection** hazard if the finalizer stores `this` somewhere reachable. The conclusion is identical in both ecosystems: don't write one.

*C# finalizer syntax — shown for recognition, not for use*

```csharp
class FileWrapper
{
    private IntPtr _handle = OpenNativeFile();

    ~FileWrapper()   // finalizer -- called by the GC, unpredictably, if at all
    {
        CloseNativeFile(_handle);   // DO NOT rely on this running promptly
    }
}
```

## The Modern Replacement — where C# genuinely surpasses Kotlin

This is the payoff of the whole chapter. Kotlin's answer to deterministic cleanup, `AutoCloseable` + `use { }`, is a **library function** — a higher-order function in the standard library that happens to call `close()` for you inside a `try/finally` it generates. C#'s answer, `IDisposable` + the **`using` statement**, is the *same idea implemented as a first-class language keyword* — and the compiler-generated code it produces is, mechanically, exactly the `try/finally` you'd have written by hand, made automatic and impossible to forget.

*using — deterministic cleanup, block form and declaration form*

```csharp
// Block form -- Dispose() guaranteed to run when the block exits, even via exception
using (var reader = new StreamReader("file1.txt"))
{
    var contents = reader.ReadToEnd();
}   // reader.Dispose() runs HERE, deterministically

// Declaration form (C# 8+) -- disposed at the end of the ENCLOSING SCOPE, no braces needed
void ProcessFile(string path)
{
    using var reader = new StreamReader(path);
    var contents = reader.ReadToEnd();
}   // reader.Dispose() runs here, at the end of the method
```

```kotlin
// Kotlin's use{} -- a library function, not a language keyword
FileInputStream("data.bin").use { stream ->
    stream.readBytes()
}   // stream closed here -- same guarantee, different mechanism (a lambda + try/finally
    //                        generated by the use{} function body, not by the compiler
    //                        recognizing a dedicated keyword)
```

What the compiler actually emits for a `using` block is precisely a `try/finally` calling `Dispose()` in the `finally` — Microsoft's own documentation shows this transformation explicitly, and it's worth internalizing because it demystifies the keyword completely: `using` is sugar over a pattern you could write by hand, exactly as Kotlin's `use { }` is sugar over the same pattern, just expressed as a lambda parameter instead of a compiler transformation.

*Multiple resources in one using, disposed in reverse order — no Kotlin equivalent syntax*

```csharp
using StreamReader numbersFile = File.OpenText("numbers.txt"),
                    wordsFile = File.OpenText("words.txt");
// both disposed at end of scope, in REVERSE declaration order: wordsFile first, then numbersFile
```

Kotlin's `use { }` handles only one resource per call (you nest calls or use `.use { a -> b.use { ... } }` for more than one); C#'s `using` natively supports declaring several disposables in one statement, an ergonomic difference worth knowing even though the underlying guarantee is identical.

### Implementing IDisposable — the Dispose pattern

A type that owns a disposable resource implements `IDisposable`'s single method, `Dispose()`. If your class merely *holds* another disposable (an instance field or property whose type implements `IDisposable`), your class should implement `IDisposable` too and cascade the call — the direct parallel to any Kotlin class that holds a `Closeable` needing to become `Closeable` itself.

*Implementing IDisposable — the class-owns-a-resource case*

```csharp
public class FileWrapper : IDisposable
{
    private readonly StreamReader _reader;
    private bool _disposed;

    public FileWrapper(string path) => _reader = new StreamReader(path);

    public string ReadAll() => _reader.ReadToEnd();

    public void Dispose()
    {
        if (_disposed) return;
        _reader.Dispose();     // cascade -- release the owned resource
        _disposed = true;
        GC.SuppressFinalize(this);   // tells the GC no finalizer work is needed
    }
}

using var wrapper = new FileWrapper("data.txt");
Console.WriteLine(wrapper.ReadAll());
```

### DisposeAsync — cleanup for async resources, no Kotlin equivalent

C# additionally has `IAsyncDisposable`/`DisposeAsync()` and an `await using` statement, for resources whose cleanup itself needs to be asynchronous (closing a network connection with a final async flush, for instance). Kotlin's coroutine world has no directly corresponding language-level construct — the closest Kotlin gets is manually calling a `suspend fun close()` inside a `try/finally` within a coroutine, without a dedicated `await using`-style keyword to guarantee and simplify it. This is covered further alongside Task/async fundamentals in [Part III — Asynchronous C#](../../../part-3-async-csharp/chapter-10-async-await/).

*await using — deterministic async cleanup, unique to C#*

```csharp
await using (var connection = await OpenConnectionAsync())
{
    await connection.SendAsync(payload);
}   // await connection.DisposeAsync() runs here, awaited, before the method continues
```

> **Key Insight:**
>
> The overall rule carries over from Kotlin essentially unchanged, with one upgrade: manage memory by letting the GC do its job and dropping references when you're done (identical advice, identical reasoning); manage *resources* — files, sockets, native handles, database connections — with `IDisposable`/`using` rather than the finalizer, exactly as Kotlin manages them with `AutoCloseable`/`use { }` rather than `finalize()`. The difference worth carrying forward is that C#'s version of this discipline is baked into the language as a keyword with compiler-verified scoping, not a standard-library convenience function — which is precisely why heavily resource-owning code (file I/O, Unity's own native-handle-backed types) leans on `using` far more pervasively in idiomatic C# than `use { }` typically appears in idiomatic Kotlin.

---

[↑ Chapter Index](../)
