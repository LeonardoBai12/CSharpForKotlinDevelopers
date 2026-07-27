---
layout: default
title: "Foundations"
parent: "Algorithm Analysis & Big O"
nav_order: 1
---

*Complexity fundamentals and the interview flow — language-agnostic material, shown here with C# code samples*

Big O notation doesn't care what language you write it in — an O(N²) loop is O(N²) whether it's Kotlin or C#. This chapter (and this whole Part) is intentionally the least "translated" material in the guide: the theory is identical to the Kotlin guide's, and what changes is only which collection or API triggers each complexity class in the .NET world. If you already know this material from the Kotlin side, treat this chapter as a fast confirmation pass with C# vocabulary, not new theory.

> **Key Insight:**
>
> Big O counts operations, not milliseconds — it measures how the number of steps grows as input N grows, independent of language, hardware, or runtime. This is precisely why the theory transfers unchanged from Kotlin: an algorithm's asymptotic behaviour is a property of the algorithm, not the language it's implemented in.

## Why It Matters for Unity/C# Work

- **Frame budget**: O(N²) work inside `Update()` on a large collection of GameObjects causes frame drops, exactly as O(N²) work inside `onBindViewHolder` causes Android jank.
- **Memory pressure**: poor space complexity triggers more frequent, more disruptive GC pauses — worse on Unity's default (historically non-generational) collector than on ART, as covered in [Garbage Collection](../../../part-1-language-data-structures/chapter-05-garbage-collection/).
- **Data & query shape**: the wrong collection type or EF Core query shape silently degrades throughput, covered fully in [The N+1 Problem](../../chapter-09-n-plus-1-problem/).
- **Interviews**: complexity analysis is expected knowledge at every mid-to-senior C#/.NET position, exactly as in the Kotlin/Android world.

## The Complexity Classes

| Notation | Name | Growth Behaviour | Signal |
| --- | --- | --- | --- |
| O(1) | Constant | Fixed, regardless of N | Excellent |
| O(log N) | Logarithmic | Halves the problem each step | Great |
| O(N) | Linear | Grows 1:1 with N | Good |
| O(N log N) | Linearithmic | N × log N — optimal sorting | Fair |
| O(N²) | Quadratic | Grows with the square of N | Bad |
| O(N³) | Cubic | Grows with the cube of N | Bad |
| O(2^N) | Exponential | Doubles for every +1 in N | Terrible |
| O(N!) | Factorial | N × (N-1) × … × 1 | Unusable |

## Asymptotic Analysis — Drop the Constants

Exactly as in Kotlin: keep only the dominant term, drop constant factors and lower-order terms.

| Raw expression | Simplified | Reason |
| --- | --- | --- |
| O(3N) | O(N) | Constant factor 3 is dropped |
| O(N + 50) | O(N) | Constant 50 is a lower-order term |
| O(N² + N) | O(N²) | N² dominates N at scale |
| O(1) + O(N) + O(N²) | O(N²) | The highest-order term always wins |

## Reading Code for Complexity

The same reading heuristics from *The Pragmatic Programmer* apply verbatim — only the syntax of the examples changes.

| Code shape | Typical Big O | Why |
| --- | --- | --- |
| Simple loop from 0 to n | O(n) | n iterations, constant work per step |
| Nested loops (m × n) | O(m × n) | Outer runs m times, inner runs n times each |
| Loop that halves its range each step | O(log n) | Binary chop: halves the remaining work |
| Recursive split + merge across all n elements | O(n log n) | log n levels of splitting, n work at each level |
| Examining all permutations of n things | O(n!) | n × (n-1) × … × 1 — combinatoric explosion |

*Examples of each shape in C#*

```csharp
// O(n) -- simple loop
foreach (var item in list) Process(item);

// O(n^2) -- nested loops
foreach (var i in list) foreach (var j in list) Compare(i, j);

// O(log n) -- binary chop: Array.BinarySearch, or manual binary search
// O(n log n) -- divide and conquer: list.OrderBy(x => x)

// O(n!) -- generating all permutations (rarely seen in production)
IEnumerable<List<int>> Permutations(List<int> items) { /* ... */ }
```

> **Interview Tip:**
>
> The four-step arc from the Kotlin guide carries over unchanged: (1) propose a working solution, (2) state its Big O, (3) say whether it's optimal, (4) improve it if not. Big O reasoning is language-agnostic, so this is one skill that transfers to a C# interview with zero relearning — only the code you write on the whiteboard changes.

---

[↑ Chapter Index](../) · [Next: Complexity Classes →](../02-complexity-classes/)
