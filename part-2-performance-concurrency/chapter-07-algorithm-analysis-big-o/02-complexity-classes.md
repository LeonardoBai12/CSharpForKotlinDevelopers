---
layout: default
title: "Complexity Classes"
parent: "Algorithm Analysis & Big O"
nav_order: 2
---

*O(1) through O(n!), with a C# example of each class*

## O(1) — Constant Time

Identical concept to Kotlin: a constant, input-size-independent number of operations, not literally "one operation."

*O(1) — array index and dictionary lookup*

```csharp
List<int> list = [10, 20, 30, 40, 50];
var first = list[0];    // O(1) -- direct address arithmetic
var last = list[4];      // O(1) -- same cost no matter the size
var size = list.Count;   // O(1) -- stored counter, not recomputed

var map = new Dictionary<string, string> { ["userId"] = "leonardo", ["role"] = "senior" };
var user = map["userId"];  // O(1) -- hash -> bucket -> value, no scan
```

| Operation | Collection | Why O(1) |
| --- | --- | --- |
| `list[index]` | `List<T>` | Address = base + index × element_size |
| `map[key]` get/set | `Dictionary<K,V>` | Hash function maps key straight to a bucket |
| `Enqueue`/`Dequeue` | `Queue<T>` | Head/tail pointers, no shifting |
| `.Count` / `.Length` | Any | Stored as a counter field, updated on mutation |
| `Push`/`Pop`/`Peek` | `Stack<T>` | Top pointer maintained, no traversal |

## O(N) — Linear Time

Identical to Kotlin's story: `List<T>.Contains()` is O(N); `HashSet<T>.Contains()` is O(1). The trap and the fix are the exact same shape.

*List.Contains() O(N) vs HashSet.Contains() O(1)*

```csharp
List<string> userIdList = [/* ... 100k items */];
HashSet<string> userIdSet = [/* ... 100k items */];

// O(N) -- scans up to 100k entries on EVERY call
if (userIdList.Contains(incomingId)) { Process(); }

// O(1) -- hash straight to the bucket, no scan
if (userIdSet.Contains(incomingId)) { Process(); }
```

> **Interview Tip:**
>
> The Unity-specific version of the classic Android RecyclerView trap: checking whether an entity ID is in a "already processed" list inside `Update()`, running once per frame for every active GameObject. With `List<T>.Contains()` on a large list, that's a real, measurable frame-time cost, every single frame. Convert to a `HashSet<T>` once, and every subsequent lookup is O(1) — identical fix, identical reasoning, just a different per-frame budget (16.6ms at 60fps) than Android's per-frame budget for scrolling.

## O(log N) — Logarithmic Time

`SortedDictionary<K,V>` and `SortedSet<T>` are C#'s red-black-tree-backed collections — the direct parallel to Kotlin's `TreeMap`/`TreeSet`, with the same O(log N) guarantee.

*O(log N) — binary search*

```csharp
int BinarySearch(int[] sorted, int target)
{
    int lo = 0, hi = sorted.Length - 1;
    while (lo <= hi)
    {
        int mid = (lo + hi) / 2;
        if (sorted[mid] == target) return mid;
        if (sorted[mid] < target) lo = mid + 1;   // discard left half
        else hi = mid - 1;                          // discard right half
    }
    return -1;
}

// The BCL already has this: Array.BinarySearch(sorted, target) -- O(log N)
```

## O(N²) — Quadratic Time

Same trap, same fix, same reasoning as Kotlin — most accidental O(N²) code collapses to O(N) with a `HashSet<T>`/`Dictionary<K,V>`.

*O(N²) trap and its O(N) fix — finding duplicates*

```csharp
// BAD -- O(N^2): compare every element against every other
List<int> FindDuplicatesSlow(List<int> list)
{
    var dupes = new List<int>();
    for (int i = 0; i < list.Count; i++)
        for (int j = 0; j < list.Count; j++)        // O(N) inside O(N) = O(N^2)
            if (i != j && list[i] == list[j]) dupes.Add(list[i]);
    return dupes;
}

// GOOD -- O(N): one pass, HashSet remembers what we've seen
List<int> FindDuplicatesFast(List<int> list)
{
    var seen = new HashSet<int>();
    return list.Where(x => !seen.Add(x)).ToList();   // Add() returns false if already present
}
```

## O(N log N) — Linearithmic Time, and a genuine C#-specific wrinkle: stability

This is where C# diverges from Kotlin in a way worth knowing precisely, not just cosmetically. Kotlin's `.sorted()` always uses TimSort — O(N log N) in every case, **and stable** (equal elements keep their relative order). C# splits this across two different APIs with two different guarantees:

- **`Array.Sort` / `List<T>.Sort`** use **introsort** (a hybrid of quicksort, heapsort, and insertion sort) — O(N log N) *guaranteed* (introsort falls back to heapsort if quicksort's recursion depth gets too deep, avoiding quicksort's O(N²) worst case), but **not stable** — two equal elements may be reordered relative to each other.
- **LINQ's `.OrderBy()` / `.OrderByDescending()`** use a **stable** sort — equal elements retain their original relative order, exactly matching Kotlin's `.sorted()` guarantee.

*Stability difference — a real, observable behavioral gap*

```csharp
var people = new List<(string Name, int Age)> { ("Bob", 30), ("Amy", 30), ("Cid", 25) };

// LINQ OrderBy -- STABLE: Bob still comes before Amy (both age 30, original order kept)
var sorted1 = people.OrderBy(p => p.Age).ToList();

// List<T>.Sort -- NOT guaranteed stable: Bob/Amy relative order may change
people.Sort((a, b) => a.Age.CompareTo(b.Age));
```

> **Interview Tip:**
>
> If a question hinges on "will equal elements keep their original order after sorting," the answer in C# depends on *which* sort API you reached for — `OrderBy` says yes, `List<T>.Sort`/`Array.Sort` says no guarantee either way. In Kotlin this question never comes up, because `.sorted()` is unconditionally stable. When translating Kotlin code that (perhaps unknowingly) relies on stability, reach for LINQ's `OrderBy`, not `List<T>.Sort`.

## O(2^N) and O(N!) — Exponential and Factorial

Unchanged in concept and in how rarely they belong in production code: exponential is "doubles for every +1 in N" (naive recursive Fibonacci, generating all subsets), factorial is "examining every permutation" (the travelling salesman problem's brute-force solution). Both are the same "avoid this at any real N" signal in C# as in Kotlin.

---

← [Previous: Foundations](../01-foundations/) · [↑ Chapter Index](../) · [Next: Practical Analysis →](../03-practical-analysis/)
