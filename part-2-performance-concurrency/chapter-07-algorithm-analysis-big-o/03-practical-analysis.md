---
layout: default
title: "Practical Analysis"
parent: "Algorithm Analysis & Big O"
nav_order: 3
---

*Reading real C#/.NET method signatures and estimating their complexity, plus common LINQ pitfalls that hide extra passes*

## The Interview Flow — Two Sum as a Case Study

The same four-step arc, the same canonical problem, translated syntax.

*Two Sum — brute force O(N²) then optimal O(N)*

```csharp
// Input: [12, 3, 4, 11, 25], target = 14

// BRUTE FORCE -- O(N^2): test every pair
int[] TwoSumBrute(int[] nums, int target)
{
    for (int i = 0; i < nums.Length; i++)
        for (int j = 0; j < nums.Length; j++)
            if (i != j && nums[i] + nums[j] == target)
                return [i, j];
    return [];
}

// OPTIMAL -- O(N): one pass, Dictionary stores values already seen
int[] TwoSumOptimal(int[] nums, int target)
{
    var seen = new Dictionary<int, int>();   // value -> index
    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];
        if (seen.TryGetValue(complement, out int j))   // O(1) lookup
            return [j, i];
        seen[nums[i]] = i;                              // remember for later
    }
    return [];
}

// Time:  O(N^2) -> O(N)
// Space: O(1)   -> O(N)   (we trade memory for speed)
```

> **Interview Tip:**
>
> `Dictionary<K,V>.TryGetValue` is the idiomatic C# equivalent of Kotlin's `key in map` combined with `map[key]` — one call does both the containment check and the value retrieval, avoiding a double lookup. Reaching for `seen.ContainsKey(x)` followed by a separate `seen[x]` is the C# equivalent of the same double-lookup inefficiency you'd want to avoid in Kotlin.

## Dictionary Internals — How O(1) Is Achieved, and a Real Difference from HashMap

The mechanics are the same as the Kotlin guide's HashMap discussion: `Dictionary<K,V>.GetHashCode()` on the key, reduced via modular arithmetic to a bucket index, direct array access into that bucket — three O(1) steps, giving O(1) overall regardless of the dictionary's size.

*Dictionary lookup — the same three internal steps as HashMap*

```csharp
// When you write: map["userId"]
var hash = "userId".GetHashCode();   // step 1: compute the hash
var index = hash % buckets.Length;    // step 2: pick a bucket
var value = buckets[index];           // step 3: O(1) array access
```

### Collisions — where .NET's Dictionary and Kotlin's HashMap genuinely diverge

This is worth stating precisely, because it's a real implementation difference, not just naming: from Java 8 onward, once a HashMap bucket accumulates more than 8 entries, the JVM converts that bucket's linked list into a **red-black tree**, capping worst-case lookup at O(log n) even under heavy hash collisions. **.NET's `Dictionary<K,V>` has no equivalent tree-conversion fallback.** A bucket in .NET's Dictionary is, and remains, a simple chain; if a poor `GetHashCode()` funnels many keys into one bucket, worst-case lookup genuinely degrades to O(n), with no automatic safety net the way Kotlin/Java's HashMap has.

| Bucket state | .NET `Dictionary<K,V>` | Kotlin/Java `HashMap` |
| --- | --- | --- |
| No collision | O(1) | O(1) |
| Few collisions | O(n) chain | O(n) chain |
| Many collisions (8+ in one bucket) | **Still O(n)** — no tree fallback | Converts to red-black tree — capped at O(log n) |

> **Key Insight:**
>
> This makes writing a correct, well-distributed `GetHashCode()` override for your own key types a slightly higher-stakes decision in C# than in Kotlin — a pathological hash function degrading a hot dictionary genuinely has no JVM-style safety net waiting to cap the damage. In practice this rarely bites you, since most types' generated or straightforward hash codes distribute well, but it's the correct, precise answer if asked "does C#'s Dictionary have the same tree-fallback HashMap has since Java 8" — it does not.

### String keys and hash caching — a real difference

Kotlin/Java's `String.hashCode()` is computed once and cached inside the `String` object for the object's lifetime — every repeat call on the same instance is O(1) after the first. **.NET's `string.GetHashCode()` is *not* cached** the same way; by default it recomputes the hash on every call (and, as a security hardening measure, .NET's string hash is randomized per-process by default, specifically to make hash-flooding denial-of-service attacks against dictionaries harder — a concern Java addressed differently). For a `string` key used in a hot loop, this is a real, measurable difference from the Kotlin/JVM behavior you might be assuming transfers unchanged.

### Reducing hash computation cost

The same general strategies from the Kotlin guide apply, translated:

- **Use simpler key types** — `int`/`long` keys hash essentially for free; prefer them over long string keys when the domain allows.
- **Pre-size with a capacity hint** to avoid rehashing: `new Dictionary<string,string>(16_000)` avoids the O(n) rehash-and-copy that happens repeatedly as an under-sized dictionary grows past its load factor.
- **Override `GetHashCode()` deliberately for custom keys** — hash only the fields that discriminate, skipping large fields that don't help distinguish instances.

## Space Complexity — The Input Rule, Unchanged

Identical rule to Kotlin's: the parameter you were handed was allocated by the caller and is never counted; only what your method allocates internally counts toward its space complexity.

```csharp
void Process(int[] array)
{
    // 'array' parameter -> NOT counted (the caller allocated it)
    foreach (var num in array) Console.WriteLine(num);   // O(1) space -- one slot, reused

    var dup = array.ToArray();   // O(N) space -- a copy that grows with the input
}
```

## Relative Timing — Why This Matters

The same table, same reasoning — Big O's practical stakes don't change with the language, only the specific frame budget you're protecting (a Unity `Update()` loop's ~16.6ms at 60fps, same order of magnitude as an Android frame).

| Big O | Operations at N = 1M | Elapsed time (at 1ms/op) | Verdict |
| --- | --- | --- | --- |
| O(1) | 1 | 1 ms | Excellent |
| O(log N) | ~20 | ~20 ms | Great |
| O(N) | 1,000,000 | ~16.7 minutes | Good |
| O(N log N) | ~20,000,000 | ~5.5 hours | Fair |
| O(N²) | 1,000,000,000,000 | 11.57 days | Bad |
| O(N³) | 10^18 | 31.7 million years | Terrible |
| O(2^N) | 10^301,030 | Heat death of the universe | Unusable |

## Best Isn't Always Best — Unchanged

The Pragmatic Programmer's caution about premature optimisation applies identically: for small, bounded N, a simpler O(n²) approach can genuinely beat a more "correct" O(n log n) one, once you account for setup cost, readability, and debuggability. Reach for the sophisticated algorithm once you've measured a real problem with real data — not preemptively.

## LeetCode Pattern Cheat Sheet

Unchanged from the Kotlin guide — these patterns and their complexities are algorithm properties, not language properties.

| Pattern | Time | Space | Why |
| --- | --- | --- | --- |
| Two Pointers | O(N) | O(1) | Single pass, two indices moving inward |
| Sliding Window | O(N) | O(1)–O(k) | Window slides once across the array |
| Binary Search | O(log N) | O(1) | Halves the search space each step |
| Dictionary / HashSet | O(N) | O(N) | One pass with O(1) lookups |
| DFS (recursive) | O(N) | O(H) | Each node once; H = tree height |
| BFS | O(N) | O(N) | Queue may hold up to N nodes |
| Merge Sort | O(N log N) | O(N) | log N levels, N work per level |
| Backtracking | O(2^N) | O(N) | Explores all subsets — exponential by nature |

---

← [Previous: Complexity Classes](../02-complexity-classes/) · [↑ Chapter Index](../)
