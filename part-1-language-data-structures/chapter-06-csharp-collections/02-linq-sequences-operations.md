---
layout: default
title: "LINQ, Sequences & Operations"
parent: "C# Collections"
nav_order: 2
---

*LINQ method syntax as the parallel to Kotlin's collection operators and sequences, deferred execution vs eager evaluation, and tuples*

## Deferred Execution — the defaults are flipped from Kotlin

This is the single most important conceptual difference in this chapter, and it's the opposite of what you'd guess by analogy. In Kotlin, collection operations (`map`, `filter`, and friends, called directly on a `List`) are **eager by default** — each call runs immediately and allocates a new intermediate list, and you *opt in* to laziness with `.asSequence()`. In C#, LINQ operators over `IEnumerable<T>` are **deferred (lazy) by default** — writing `numbers.Where(...).Select(...)` builds up a query description and does no actual work yet; the query only runs when you iterate it (a `foreach`, or a terminal call like `.ToList()`, `.First()`, `.Count()`).

*LINQ is lazy by default — nothing has run yet after this line*

```csharp
var query = Enumerable.Range(1, 1_000_000)
    .Select(x => x * 2)     // NOT executed yet -- just builds up the query
    .Where(x => x > 1000)   // still not executed
    .Take(10);               // still not executed -- and this ensures early exit later

var results = query.ToList();  // NOW it runs -- a single fused pass, stopping after 10
```

```kotlin
// Kotlin: the equivalent EAGER chain runs immediately, allocating at each step,
// unless you explicitly opt in with .asSequence() first (see the Kotlin guide's
// Collections chapter for the eager-vs-Sequence comparison this mirrors).
val eager = (1..1_000_000).map { it * 2 }.filter { it > 1000 }.take(10)
```

| | Kotlin (direct collection call) | Kotlin `.asSequence()` | C# `IEnumerable<T>` LINQ |
| --- | --- | --- | --- |
| Default execution | Eager | Lazy | **Lazy** |
| Opt-in keyword for the other mode | `.asSequence()` for lazy | `.toList()` to force eager | `.ToList()`/`.ToArray()` to force eager |
| Intermediate allocations | One new list per operator | None (fused single pass) | None (fused single pass) |

> **Key Insight:**
>
> Because LINQ's default is already lazy, C# doesn't need a separate "Sequence" concept the way Kotlin does — plain `IEnumerable<T>` chains already get the fused, no-intermediate-allocation behaviour Kotlin has to opt into. The practical trap this creates, with no real Kotlin parallel: a LINQ query captured in a variable and iterated **twice** re-runs the entire computation from scratch each time (including re-querying a database if the source is `IQueryable`), because nothing was ever cached — call `.ToList()` once if you intend to use the results more than once, exactly the discipline you'd apply to a Kotlin Sequence you planned to consume twice.

## The Common Operation Toolkit — LINQ method-for-method against Kotlin

Nearly every operator in the Kotlin guide's toolkit has a direct, same-behaviour LINQ counterpart — the mapping below is almost entirely 1:1.

| Family | Kotlin | LINQ (C#) |
| --- | --- | --- |
| Transform | `map` | `Select` |
| Transform | `flatMap` | `SelectMany` |
| Transform | `flatten` (on List<List<T>>) | `SelectMany(x => x)` |
| Filter | `filter` | `Where` |
| Filter | `filterNot { }` | `Where(x => !predicate(x))` |
| Filter | `take(n)` / `drop(n)` | `Take(n)` / `Skip(n)` |
| Filter | `takeWhile { }` | `TakeWhile(...)` |
| Aggregate | `reduce { }` | `Aggregate((a, b) => ...)` (no-seed overload) |
| Aggregate | `fold(seed) { }` | `Aggregate(seed, (a, b) => ...)` |
| Aggregate | `sum()`, `count()`, `min()`, `max()`, `average()` | `Sum()`, `Count()`, `Min()`, `Max()`, `Average()` |
| Element | `first()` / `firstOrNull()` | `First()` / `FirstOrDefault()` |
| Element | `single { }` | `Single(...)` (throws if 0 or >1 match) |
| Element | `find { }` | `FirstOrDefault(...)` |
| Order | `sorted()` / `sortedBy { }` | `OrderBy(x => x)` |
| Order | `sortedByDescending { }` | `OrderByDescending(...)` |
| Order | `reversed()` | `Reverse()` |
| Group | `groupBy { }` | `GroupBy(...)` |
| Group | `partition { }` | No direct method — split with two `.Where()` calls, or `.ToLookup(predicate)` |
| Group | `chunked(n)` | `Chunk(n)` (.NET 6+) |
| Group | `associateBy { }` | `ToDictionary(keySelector)` |
| Distinct | `distinct()` | `Distinct()` |

*Transformation — map/flatMap/flatten vs Select/SelectMany*

```csharp
int[] numbers = [1, 2, 3];

// Select -- transforms each element; result has the SAME size (3 -> 3)
numbers.Select(x => x * 2);                      // [2, 4, 6]

// SelectMany -- each element becomes a sequence, then all are flattened
numbers.SelectMany(x => new[] { x, x * 10 });    // [1, 10, 2, 20, 3, 30]

// Real example: all tags across all articles, de-duplicated
var allTags = articles.SelectMany(a => a.Tags).Distinct();
```

*Grouping — GroupBy and the missing partition*

```csharp
string[] words = ["apple", "ant", "banana", "cherry", "avocado"];

// GroupBy -- builds groupings keyed by the first letter
var byFirst = words.GroupBy(w => w[0]);
// a: [apple, ant, avocado], b: [banana], c: [cherry]

// No built-in Partition -- two Where() calls do the job LINQ has no single method for
var shortWords = words.Where(w => w.Length <= 5).ToList();
var longWords = words.Where(w => w.Length > 5).ToList();
```

```kotlin
val (shortWords, longWords) = words.partition { it.length <= 5 }   // one call in Kotlin
```

*Aggregation and element access — Aggregate vs reduce/fold*

```csharp
int[] nums = [1, 2, 3, 4, 5];

nums.Sum();                              // 15
nums.Aggregate((acc, n) => acc + n);      // 15  (no seed; throws if empty -- like reduce)
nums.Aggregate(100, (acc, n) => acc + n); // 115 (seed = 100; safe on empty -- like fold)
nums.FirstOrDefault(n => n > 3);          // 4   (first match, or default(int) = 0)
nums.Single(n => n == 3);                  // 3   (throws if 0 or >1 match)

// Aggregate can change the result type, exactly like fold:
nums.Aggregate("", (acc, n) => acc + n);   // "12345"
```

> **Interview Tip:**
>
> Kotlin's `find { }` and `firstOrNull { }` both return `null` on no match, matching the language's null-safety story. LINQ's `FirstOrDefault()` returns **`default(T)`** on no match — `null` for reference types, but `0` for `int`, `false` for `bool`, and so on for value types. This is a real trap when translating: `nums.FirstOrDefault(n => n > 100)` on `[1,2,3]` returns `0`, which is indistinguishable from "found the value zero." Use the `FirstOrDefault(predicate, fallback)` overload, or switch to a nullable projection, when zero is a valid data value.

## Query Syntax — the LINQ-only alternative surface

As introduced in [Idiomatic C#](../../chapter-03-idiomatic-csharp/03-language-features/), every method-syntax LINQ chain has an equivalent SQL-like query-syntax form, with no Kotlin parallel at all:

```csharp
var query = from article in articles
            where article.Tags.Contains("kotlin")
            orderby article.PublishedAt descending
            select article.Title;
```

Both forms compile to the same IL; which one you reach for is a readability choice, most often decided by whether the query has a `join` (query syntax reads more naturally for joins) or is a simple filter/project (method syntax is more common and more composable).

## String Concatenation — StringBuilder, unchanged from Kotlin's story

`string` in C# is immutable, exactly like Kotlin's `String` — every `+` concatenation allocates a brand-new string and copies both operands' characters. The same quadratic trap applies identically: accumulating with `+=` inside a loop over N items costs O(N² · L); `StringBuilder`, maintaining a mutable internal buffer and doubling capacity as needed (the same amortized-growth strategy as `List<T>`), brings that down to O(N · L).

*StringBuilder — same class name, same fix, same reasoning as Kotlin*

```csharp
// BAD -- a new string allocated on every iteration, O(N^2 * L) total
var result = "";
foreach (var item in list) result += item;

// GOOD -- StringBuilder appends in place, O(N * L) total
var sb = new StringBuilder();
foreach (var item in list) sb.Append(item);
var result2 = sb.ToString();

// Idiomatic shortcut for the common "join with separator" case:
var joined = string.Join(", ", list);   // Kotlin's joinToString(), same idea
```

The Roslyn compiler performs the same automatic optimization `kotlinc` does for simple cases: a single interpolated string or a short `+` chain outside a loop compiles down to efficient concatenation (or a `DefaultInterpolatedStringHandler`, C#'s more advanced mechanism covered in the language's attribute reference) without you reaching for `StringBuilder` explicitly. The danger, exactly as in Kotlin, is `+=` **inside a loop** — the compiler does not retroactively turn that into a `StringBuilder`, and the quadratic cost is real.

> **Interview Tip:**
>
> Same rule as the Kotlin guide's, translated: reach for `string.Join(...)` (LINQ/BCL's `joinToString()`) or build with `StringBuilder` explicitly. Never accumulate with `+=` inside a loop.

## Quick Decision Guide

| You need… | Use |
| --- | --- |
| Ordered elements, duplicates allowed | `List<T>` |
| Frequent random access by index | `List<T>` |
| Frequent insert/remove at both ends | `LinkedList<T>` / `Queue<T>` / `Stack<T>` |
| Unique elements, fastest membership test | `HashSet<T>` |
| Unique elements kept sorted | `SortedSet<T>` |
| Key-value pairs, O(1) access | `Dictionary<K,V>` |
| Key-value pairs sorted by key | `SortedDictionary<K,V>` |
| A large collection + multiple chained ops | Plain `IEnumerable<T>` LINQ (already lazy — no opt-in needed) |
| Genuinely immutable, no mutable escape hatch | `ImmutableList<T>` / `ImmutableDictionary<K,V>` |
| Thread-safe concurrent read/write | `ConcurrentDictionary<K,V>` ([Part II](../../../part-2-performance-concurrency/chapter-08-concurrent-collections/)) |
| Build a string from many parts | `StringBuilder` / `string.Join(...)` |

### Best practices

- Prefer `IEnumerable<T>`/`IReadOnlyList<T>` in public method signatures over the concrete `List<T>`, so the implementation can change freely — the same discipline as exposing Kotlin's read-only `List` interface instead of `ArrayList`.
- Remember `IReadOnlyList<T>` is a view, not a guarantee — use `System.Collections.Immutable` when you truly need callers unable to mutate the underlying data.
- Replace hand-written loops with LINQ operators (`Select`, `Where`, `GroupBy`) — same clarity payoff as reaching for Kotlin's collection operators over manual iteration.
- Remember LINQ's laziness: call `.ToList()` once if you plan to enumerate a query more than once, or you'll silently re-run the whole pipeline each time.
- Watch `FirstOrDefault`/`SingleOrDefault` on value-type sequences — `default(T)` is a real value (`0`, `false`), not a signal that nothing was found.

---

← [Previous: Collection Types](../01-collection-types/) · [↑ Chapter Index](../)
