---
layout: default
title: "Collection Types"
parent: "C# Collections"
nav_order: 1
---

*List&lt;T&gt;, Dictionary&lt;K,V&gt;, HashSet&lt;T&gt;, arrays, and immutable collections, compared with Kotlin's List/Set/Map and mutable/immutable split*

## The Collection Hierarchy — a real difference in how mutability is expressed

Kotlin's collection hierarchy makes mutability a **type-level** distinction: `List<T>` is read-only, `MutableList<T>` is a separate type, and a function that accepts a `List<T>` is telling you, in the type system, that it will not modify the collection. .NET's core generic collection interfaces don't split this way — `List<T>`, `Dictionary<K,V>`, and friends are mutable by default, and "read-only" is expressed instead through **separate, narrower interfaces** (`IReadOnlyList<T>`, `IReadOnlyDictionary<K,V>`) that a mutable collection also happens to implement.

*The type hierarchy*

```csharp
IEnumerable<T>
  ICollection<T>            -- mutable: Add, Remove, Clear
    IList<T>                -- ordered, indexed, allows duplicates
    ISet<T>                 -- no duplicates
  IReadOnlyCollection<T>     -- read-only view
    IReadOnlyList<T>
    (IDictionary<K,V> and IReadOnlyDictionary<K,V> are separate hierarchies, like Kotlin's Map)
```

*Read-only view over a mutable list — the same 'not actually immutable' trap as Kotlin*

```csharp
List<string> mutable = ["A", "B"];
IReadOnlyList<string> readOnly = mutable;   // a read-only VIEW of the same list
// readOnly.Add("C");                        // COMPILE ERROR -- no Add() on the interface

mutable.Add("C");                            // but the underlying list is still mutable
Console.WriteLine(readOnly.Count);           // 3 -- the "read-only" view sees the change
```

```kotlin
val readOnly: List<String> = mutableListOf("A", "B")
val backdoor = readOnly as MutableList<String>
backdoor.add("C")
println(readOnly)   // [A, B, C] -- same trap, same underlying reason
```

> **Interview Tip:**
>
> This is the same "read-only is not the same as immutable" trap as Kotlin, for the identical underlying reason: an `IReadOnlyList<T>` reference is simply a narrower *view* — it doesn't guarantee the object behind it can't be mutated through some other reference that still holds the wider `IList<T>`/`List<T>` type. For a true immutability guarantee in C#, reach for the `System.Collections.Immutable` package's `ImmutableList<T>`/`ImmutableDictionary<K,V>` — genuinely immutable, structurally-shared collections with no mutable escape hatch, the closer parallel to what people often *assume* Kotlin's `listOf()` already gives them (it doesn't, either — see above).

## Lists — Ordered Collections

.NET's `List<T>` is the direct parallel to Kotlin's `ArrayList` — both are backed by a **dynamic array**, both give O(1) random access by index and O(1) amortized append, both pay O(n) for insertion/removal in the middle because subsequent elements must shift. .NET's `LinkedList<T>` mirrors Kotlin's `LinkedList` node-for-node: a doubly-linked chain, O(1) insertion/removal at the ends, O(n) random access.

| Type | Mutability | Backed By | Kotlin equivalent |
| --- | --- | --- | --- |
| `List<T>` | Mutable | Dynamic array | `ArrayList<T>` / `mutableListOf()` |
| `T[]` (array) | Fixed-size, elements mutable | Contiguous block | `Array<T>` |
| `LinkedList<T>` | Mutable | Doubly linked list | `LinkedList<T>` |
| `IReadOnlyList<T>` | Read-only view | (whatever backs the underlying list) | `List<T>` (Kotlin's read-only interface) |
| `ImmutableList<T>` | Genuinely immutable | Persistent tree structure | No exact equivalent — closest is `kotlinx.collections.immutable` |

*Creating lists*

```csharp
// Fixed-size array
int[] numbers = [1, 2, 3, 4];

// List<T> -- the everyday mutable, growable collection
List<string> fruits = ["Apple", "Banana", "Cherry"];
fruits.Add("Date");

// Read-only VIEW (not a true immutability guarantee -- see above)
IReadOnlyList<string> readOnlyFruits = fruits;
```

The same complexity table from the Kotlin guide applies verbatim, because both List<T> and ArrayList are the same data structure under a different name:

| Operation | List&lt;T&gt; / ArrayList | LinkedList | Why |
| --- | --- | --- | --- |
| Access by index | O(1) | O(n) | Array does address arithmetic; linked list must traverse |
| Add at end | O(1) amortized | O(1) | List may resize; linked list updates the tail pointer |
| Insert at start | O(n) | O(1) | List shifts everything; linked list fixes 2 pointers |
| Search (Contains) | O(n) | O(n) | Neither has an index into values; both scan |

## Sets — Unique Elements

`HashSet<T>` is Kotlin's `hashSetOf()` under a different name — a hash-table-backed set giving O(1) average membership testing, exactly the same "convert a repeatedly-checked list into a set" optimization applies identically in both languages. `SortedSet<T>` (a red-black tree) is C#'s equivalent of `java.util.TreeSet`.

| Type | Order | Backed By | Lookup | Kotlin equivalent |
| --- | --- | --- | --- | --- |
| `HashSet<T>` | None | Hash table | O(1) average | `hashSetOf()` |
| `SortedSet<T>` | Sorted | Red-black tree | O(log n) | `java.util.TreeSet` |

Kotlin's `linkedSetOf()` (insertion-order-preserving hash set) has no direct built-in .NET equivalent — `HashSet<T>` makes no ordering guarantee at all, and .NET's standard library has no `LinkedHashSet<T>`. If insertion order matters, the idiomatic .NET substitute is `Dictionary<T, byte>` used as a set (keys only, value ignored) or an `OrderedDictionary`, since dictionaries in modern .NET do preserve insertion order as an implementation detail (though it's not part of the documented contract the way `LinkedHashMap` is in the JVM world).

## Maps — Key-Value Pairs

`Dictionary<K,V>` is C#'s `HashMap`. The behavior and performance story are identical — O(1) average lookup via hashing — with one small, concrete difference worth flagging: **`Dictionary<K,V>` does not allow a null key at all** (it throws `ArgumentNullException` the moment you try), whereas Kotlin's `HashMap` explicitly special-cases and permits exactly one null key.

| Type | Order | Null Keys | Lookup | Kotlin equivalent |
| --- | --- | --- | --- | --- |
| `Dictionary<K,V>` | Not guaranteed (in practice, often insertion order) | **Not allowed — throws** | O(1) average | `HashMap` (allows one null key) |
| `SortedDictionary<K,V>` | Sorted by key | Not allowed | O(log n) | `java.util.TreeMap` |

*Dictionary — no null-key special case, unlike HashMap*

```csharp
var map = new Dictionary<string, int>();
map["key"] = 100;
// map[null] = 42;   // ArgumentNullException -- Dictionary rejects null keys outright

// Compare Kotlin, where this is explicitly supported:
// val map = mutableMapOf<String?, Int>()
// map[null] = 42     // OK -- HashMap special-cases null to hash 0
```

> **Interview Tip:**
>
> If you're translating Kotlin code that leans on `HashMap`'s single-null-key allowance (a sentinel "no key" case, for instance), that pattern needs to change shape in C# — either use a nullable-key-friendly wrapper type, a sentinel non-null value, or check for the "no key" case before ever touching the dictionary. This is a small but real behavioral divergence, not just a naming difference.

## Structs in Collections — a genuinely new performance dimension

Because C# lets you declare `struct` types (see [Memory & Hashing Fundamentals](../../chapter-04-memory-hashing/)), a `List<SomeStruct>` or `SomeStruct[]` stores every element's *actual data* inline, contiguously — there is no per-element heap allocation or pointer indirection at all. A Kotlin `List<SomeDataClass>` (or a C# `List<SomeClass>`) is, underneath, always an array of *references* to separately heap-allocated objects. For workloads that create and iterate huge numbers of small, short-lived elements — a Unity particle system, a physics simulation, a big batch of small DTOs — backing a collection with a `struct` element type instead of a `class`/`record class` can be a significant, measurable performance win with literally no Kotlin equivalent lever to pull.

---

[↑ Chapter Index](../) · [Next: LINQ, Sequences & Operations →](../02-linq-sequences-operations/)
