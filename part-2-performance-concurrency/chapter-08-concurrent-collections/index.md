---
layout: default
title: "ConcurrentDictionary & Concurrent Collections"
parent: "Part II — Performance & Concurrency Theory"
nav_order: 2
has_children: true
---

*Thread safety in .NET: ConcurrentDictionary, ConcurrentQueue/Stack/Bag, and BlockingCollection — the parallel to java.util.concurrent's collections used from Kotlin*

A plain `Dictionary<K,V>` is exactly as unsafe under concurrent access as a plain Kotlin `HashMap` — two threads reading and writing simultaneously can corrupt its internal state silently, with no exception thrown, and a resize racing a read can, in the worst case, corrupt the structure or loop forever. The failure mode, and the fix, translate directly.

*The race condition a plain Dictionary permits — identical shape to Kotlin's HashMap*

```csharp
var map = new Dictionary<string, int>();   // NOT thread-safe

// Thread A and Thread B run this simultaneously:
// map["count"] = (map.GetValueOrDefault("count", 0)) + 1;
//
// Both read 0, both write 1 -> final value is 1, not 2 (lost update).
// Worse, a concurrent resize can corrupt the internal arrays entirely.
```

## Three Approaches — Why ConcurrentDictionary Wins

| Approach | Thread-safe | Performance | Use case |
| --- | --- | --- | --- |
| `Dictionary<K,V>` | No | Fast | Single-threaded only |
| `Dictionary<K,V>` + `lock` | Yes | Slow — one global lock | Low concurrency |
| `ConcurrentDictionary<K,V>` | Yes | Fast — fine-grained locking | Production multithreading |

`ConcurrentDictionary<K,V>` — the direct parallel to `ConcurrentHashMap` — partitions its internal storage so that most operations don't need to lock the entire structure: reads are largely lock-free, and writes take fine-grained, per-segment locks rather than one global lock covering every entry. Threads operating on different segments proceed in parallel; a `Dictionary` wrapped in one big `lock` serializes everything, exactly as `Collections.synchronizedMap()` does in the JVM world.

## Big O Under Concurrency — Unchanged from Kotlin's Story

`ConcurrentDictionary<K,V>` shares `Dictionary<K,V>`'s Big O — all operations remain amortised O(1). The cost of thread safety shows up in the constant factor (a small locking/atomic overhead), not in the asymptotic class, exactly as with `ConcurrentHashMap` vs plain `HashMap`.

| Operation | `Dictionary<K,V>` | `ConcurrentDictionary<K,V>` | Note |
| --- | --- | --- | --- |
| `TryGetValue` | O(1) | O(1) | Largely lock-free read |
| indexer set | O(1) avg | O(1) avg | Segment-level lock on write |
| `TryAdd` | manual | O(1) | Atomic — no external sync |
| `GetOrAdd` | manual | O(1)* | Factory runs only on a cache miss (usually — see below) |
| `AddOrUpdate` | manual | O(1)* | Atomic insert-or-combine |
| `Count` | O(1) | O(1) | Approximate under concurrency |

\* The dictionary access is O(1); the factory delegate you pass may have its own complexity — that cost is yours, not the dictionary's.

## Atomic Operations Reference

Each of these executes as a single indivisible unit, eliminating race conditions without a manual `lock` block — the same value proposition as `ConcurrentHashMap`'s atomic methods.

### TryAdd — insert only if the key is missing

*TryAdd — the direct parallel to putIfAbsent*

```csharp
var map = new ConcurrentDictionary<string, int>();
map["key"] = 5;

bool addedA = map.TryAdd("key", 99);   // key exists -> false, map unchanged
bool addedB = map.TryAdd("new", 99);   // key absent -> true, inserts 99
```

### GetOrAdd — lazy cache population, with a sharp edge Kotlin's computeIfAbsent doesn't have

The primary pattern for thread-safe lazy initialisation — a clean replacement for double-checked locking, exactly like `computeIfAbsent`. **The sharp edge:** unlike Kotlin's `computeIfAbsent`, which guarantees the lambda runs at most once per key, `ConcurrentDictionary.GetOrAdd`'s factory-delegate overload can run the factory **more than once** under concurrent contention on the same missing key — only one of the resulting values actually gets stored, but any side effects inside a factory that ran and "lost" still happened.

*GetOrAdd — same everyday use, but read the fine print*

```csharp
var cache = new ConcurrentDictionary<string, UserProfile>();

// Usually runs the factory only on a miss -- but under concurrent access to the
// SAME missing key, the factory can run more than once; only one result is kept.
var profile = cache.GetOrAdd("user123", id => Database.FetchProfile(id));

// Second call: key present -> factory never runs, cached value returned
cache.GetOrAdd("user123", id => Database.FetchProfile(id));
```

> **Key Insight:**
>
> If your factory delegate has side effects beyond computing its return value (an API call with billing implications, a log write, a metric increment), `GetOrAdd`'s "may run more than once under contention" behavior is a genuine, documented divergence from Kotlin's `computeIfAbsent` guarantee. Prefer the `Lazy<T>`-wrapped-in-`GetOrAdd` pattern, or a `SemaphoreSlim`-guarded double-check (covered in [Part III](../../../part-3-async-csharp/chapter-10-async-await/03-cancellation-exceptions/)), when the factory must run exactly once.

### AddOrUpdate — insert or combine

The direct parallel to `merge` — inserts if absent, or runs an update function combining the old and new value if present.

*AddOrUpdate — atomic counter, the direct parallel to merge*

```csharp
var wordCount = new ConcurrentDictionary<string, int>();

wordCount.AddOrUpdate("csharp", 1, (key, old) => old + 1);   // absent -> inserts 1
wordCount.AddOrUpdate("csharp", 1, (key, old) => old + 1);   // present -> 1+1 = 2
wordCount.AddOrUpdate("csharp", 1, (key, old) => old + 1);   // 2+1 = 3
Console.WriteLine(wordCount["csharp"]);   // 3
```

### Choosing the right operation

| Operation | Key absent | Key exists | Delegate lazy? |
| --- | --- | --- | --- |
| indexer set | Inserts | Overwrites | — |
| `TryAdd` | Inserts | Ignores | — |
| `GetOrAdd` | Runs factory, inserts | Ignores | Usually — may run >1x under contention |
| `AddOrUpdate` | Inserts value | Runs update delegate | Only on update |
| `TryUpdate(k, new, comparand)` | Ignores | Updates only if current value matches `comparand` | — (CAS) |
| `TryRemove` | Ignores | Removes, returns removed value | — |

## Real-World Unity/C# Patterns

### Thread-safe asset/data cache

The Unity/C# parallel to the Kotlin guide's image cache: background threads (or `Task.Run` work) populate a cache that the main thread reads from, with `GetOrAdd` guaranteeing each key is computed once (modulo the contention caveat above).

*Thread-safe cache — same shape as ConcurrentHashMap's computeIfAbsent pattern*

```csharp
public class AssetCache
{
    private readonly ConcurrentDictionary<string, Texture2D> _cache = new();

    public Texture2D Get(string url) =>
        _cache.GetOrAdd(url, DownloadTexture);

    public void Invalidate(string url) => _cache.TryRemove(url, out _);
    public void Clear() => _cache.Clear();
}
```

> **Warning:**
>
> Most Unity engine APIs (anything touching a `Texture2D`, `GameObject`, or scene) are **not thread-safe and must be called from the main thread** — a constraint with no exact Android equivalent (Android's UI thread restriction is similar in spirit, but Unity's extends much further into asset/engine-object APIs generally). A `ConcurrentDictionary` protects the *cache itself* from concurrent corruption, but it does not make it safe to construct or mutate a `Texture2D` off the main thread. The typical pattern: do the actual data fetch (network, disk, decode into raw bytes) on a background thread, cache raw results in a `ConcurrentDictionary`, then marshal the final engine-object creation back onto the main thread.

## ConcurrentDictionary vs async/Task State

In modern C#, exactly as modern Kotlin favours `StateFlow`/`Mutex` over `ConcurrentHashMap` for observable UI state, C# favours dedicated async-friendly primitives — covered fully in [Part III](../../../part-3-async-csharp/chapter-10-async-await/) — for coordinating state across `async`/`await` code. `ConcurrentDictionary` remains the right tool for pure caches and lookup tables accessed from multiple threads, not for orchestrating complex asynchronous state machines.

| Tool | Best for |
| --- | --- |
| `ConcurrentDictionary` | Caches and lookup tables across threads |
| `IObservable<T>` / an `event` | Observable state changes |
| `SemaphoreSlim` | Async-aware mutual exclusion (the `await`-compatible parallel to Kotlin's `Mutex`) |

## Other Concurrent Collections

| .NET Collection | Read | Write | Best for | Kotlin/Java parallel |
| --- | --- | --- | --- | --- |
| `ConcurrentDictionary<K,V>` | Fast | Fast (segment lock) | Cache, lookup table | `ConcurrentHashMap` |
| `ConcurrentQueue<T>` | Fast (lock-free) | Fast (lock-free) | Producer/consumer, FIFO | `ConcurrentLinkedQueue` |
| `ConcurrentStack<T>` | Fast (lock-free) | Fast (lock-free) | Producer/consumer, LIFO | No direct java.util.concurrent equivalent |
| `ConcurrentBag<T>` | Fast | Fast | Unordered work items, thread-local optimisation | No direct equivalent |
| `BlockingCollection<T>` | Medium (blocks when empty) | Medium (blocks when full, if bounded) | Bounded producer/consumer with backpressure | `LinkedBlockingQueue` |

`ConcurrentBag<T>` is worth calling out as genuinely distinctive: it optimises specifically for the case where the *same thread* that added an item is likely to be the one removing it, maintaining thread-local lists under the hood to avoid contention — a specialised design with no direct `java.util.concurrent` counterpart.

---

[↑ Chapter Index](../)
