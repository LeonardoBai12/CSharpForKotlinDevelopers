---
layout: default
title: "Memory & Hashing Fundamentals"
parent: "Part I — C# Language & Data Structures"
nav_order: 4
has_children: true
---

*Stack vs heap, value types vs reference types, boxing/unboxing, GetHashCode/Equals, and record vs data class equality semantics*

The Kotlin guide's memory chapter opens with arrays as contiguous memory and the equals/hashCode contract. Both of those transfer to C# almost unchanged — arrays are still a contiguous span of memory, hash tables still turn a key into a bucket index in O(1) average time. What's genuinely new here, and the reason this chapter exists in a form the Kotlin guide's doesn't need, is the **value type vs reference type** split: C# gives *you* the choice of which one your own types use, a choice Kotlin never presents.

## Value Types vs Reference Types — the choice Kotlin doesn't give you

In Kotlin, every type you declare — `class`, `data class`, `enum class` — is a reference type. The JVM's `Int`, `Boolean`, and friends behave like value types under the hood purely as a compiler optimization (autoboxing when needed), but you never declare your own value type; that decision is made for you, everywhere, uniformly.

In C#, `struct` and `class` are two genuinely different declarations, and choosing between them for your own types is a decision you make constantly. A **reference type** (`class`) lives on the heap; a variable of that type holds a *pointer* to the object. Assignment copies the pointer — both variables now refer to the same object, and mutating through one is visible through the other. A **value type** (`struct`) is, conceptually, the data itself; assignment copies the *entire value*. Two variables holding "the same" struct are two fully independent copies from the moment of assignment onward.

*The defining difference — assignment*

```csharp
public class RefPoint { public int X, Y; }
public struct ValPoint { public int X, Y; }

// Reference type: 'b' is the SAME object as 'a'
var a = new RefPoint { X = 1, Y = 2 };
var b = a;
b.X = 99;
Console.WriteLine(a.X);   // 99 -- mutating b also changed a

// Value type: 'd' is an INDEPENDENT COPY of 'c'
var c = new ValPoint { X = 1, Y = 2 };
var d = c;
d.X = 99;
Console.WriteLine(c.X);   // 1 -- mutating d did NOT touch c
```

| | Reference type (`class`) | Value type (`struct`) |
| --- | --- | --- |
| Typical storage | Heap | Stack (locals/params) or inline within its container |
| Assignment copies | The reference (pointer) | The entire value |
| Passed to a method | The reference (callee can't reassign the caller's variable, but *can* mutate shared state through it) | A full copy, by default (mutations inside the method don't affect the caller unless passed `ref`) |
| Default value | `null` | All fields zeroed/defaulted — never `null` itself |
| Kotlin equivalent | Every Kotlin `class` | **None** — Kotlin has no user-declarable value type |
| Garbage collected? | Yes | Only if boxed (see below); otherwise reclaimed when it goes out of scope |

> **Key Insight:**
>
> This is the one idea in this whole guide most worth over-learning, because it's the source of more subtle bugs in Unity code than any other single language feature: **a struct has no concept of "the same instance."** Every time a struct is assigned, passed as a parameter, or returned from a property, you get a copy. `transform.position.x = 5` compiles and runs — and does *nothing* — because `.position` returns a *copy* of a `Vector3` struct, and you just mutated the copy, not the Transform. There is no Kotlin bug shaped like this one, because Kotlin has no user-facing value types to produce it.

### Why value types exist: avoiding heap allocation and GC pressure

The payoff for structs' copy-everywhere behaviour is performance: a struct local variable or array element can live entirely on the stack, or inline inside whatever array/object contains it, with **no heap allocation and nothing for the garbage collector to track**. An `array of struct` is one contiguous block containing the actual data of every element, back to back — not, as with a reference type, an array of pointers scattered across the heap. This matters enormously in a Unity game loop: a `List<Vector3>` of a million positions is one tight memory block with excellent cache locality; a `List<SomeReferenceType>` of a million positions is a million individually-allocated heap objects the GC has to track and eventually walk, straight into the topic of the next chapter.

## Boxing and Unboxing — a cost with no Kotlin equivalent

Because `object` (the ultimate base type everything derives from) is a reference type, storing a value type where an `object` is expected requires **boxing** — the runtime allocates a heap object and copies the struct's value into it. Reading it back out as the value type again is **unboxing** — copying the value back out of that heap box. Every box is a real heap allocation and a real GC-tracked object; every unbox is a copy. Kotlin's JVM has a directly analogous concept (autoboxing `Int` to `Integer`), but it is far less visible day to day because Kotlin's generic collections handle it transparently and consistently; C#'s boxing shows up specifically whenever a `struct` crosses into non-generic `object`-typed code (an older, non-generic collection, `object`-typed method parameters, or exercising `is`/pattern matching against a struct through an `object` reference).

*Boxing — a struct copied onto the heap the moment it's treated as `object`*

```csharp
int i = 42;              // a plain value type, on the stack
object boxed = i;          // BOXING: heap-allocates a copy of 42
int unboxed = (int)boxed;  // UNBOXING: copies the value back out

// Generic collections avoid this entirely -- the whole reason List<T> beats ArrayList
List<int> noBoxing = [1, 2, 3];       // ints stored directly, no boxing
System.Collections.ArrayList boxing = [1, 2, 3]; // each int boxed to object
```

## Equality: == vs ReferenceEquals — the same two questions as Kotlin, different defaults per type kind

Kotlin gives you exactly two equality operators regardless of type: `==` (structural, calls `equals()`) and `===` (referential). C# splits this differently, and — this is the detail that actually matters — **the default behaviour of `==` itself changes depending on whether you're comparing a class, a struct, or a record**, because C# doesn't route `==` through a single virtual method the way Kotlin routes `==` through `equals()` for everything.

| Type kind | Default `==` behaviour | Kotlin parallel |
| --- | --- | --- |
| Plain `class` | Reference equality (same object?) | A plain Kotlin `class` with no `equals()` override — also reference equality |
| Plain `struct` | Value equality via reflection (slow) — but no `==` operator generated at all unless you write one | No equivalent — Kotlin has no plain-struct concept |
| `record class` | Compiler-generated value equality (property by property) | `data class` — same generated behaviour |
| `record struct` | Compiler-generated value equality, no reflection (fast) | No equivalent |

*The equality story across all four kinds*

```csharp
class PlainClass { public int Id; }
var p1 = new PlainClass { Id = 1 };
var p2 = new PlainClass { Id = 1 };
Console.WriteLine(p1 == p2);              // false -- reference equality, no override

record RecordClass(int Id);
var r1 = new RecordClass(1);
var r2 = new RecordClass(1);
Console.WriteLine(r1 == r2);              // true -- compiler-generated value equality

Console.WriteLine(ReferenceEquals(r1, r2)); // false -- still two distinct objects
```

```kotlin
class PlainClass(val id: Int)
val p1 = PlainClass(1); val p2 = PlainClass(1)
p1 == p2       // false -- reference equality, no equals() override

data class DataClass(val id: Int)
val r1 = DataClass(1); val r2 = DataClass(1)
r1 == r2       // true -- generated structural equality

r1 === r2      // false -- still two distinct objects
```

`ReferenceEquals(a, b)` is C#'s direct equivalent of Kotlin's `===` — a static method rather than an operator, but the same unconditional "are these the exact same object" question, and it always answers that question regardless of whether the type overrides `==`.

## GetHashCode() and the Equals/GetHashCode Contract

Every C# object exposes `GetHashCode()` — precisely `hashCode()` under a different name — and the contract binding it to `Equals()` is *identical, word for word*, to Kotlin's: **if two objects are equal, they must return the same hash code.** The reverse doesn't have to hold (different objects may share a hash — a collision), but equal objects with different hash codes breaks every hash-based collection that relies on the contract, exactly as in the Kotlin guide's HashMap discussion.

*The contract, and what breaks it — same failure mode as Kotlin*

```csharp
// BAD: Equals compares Id, but GetHashCode is never overridden (uses identity hash)
class BadKey
{
    public string Id;
    public override bool Equals(object? obj) => obj is BadKey other && other.Id == Id;
    // no GetHashCode override -> inconsistent with Equals!
}
var set = new HashSet<BadKey> { new BadKey { Id = "1" } };
set.Contains(new BadKey { Id = "1" });   // false! -- looked in the wrong bucket

// GOOD: let a record generate both, consistently
record GoodKey(string Id);
new HashSet<GoodKey> { new GoodKey("1") }.Contains(new GoodKey("1"));   // true
```

> **Key Insight:**
>
> A `record` (either `record class` or `record struct`) generates a correct, mutually-consistent `Equals`/`GetHashCode` pair for free — precisely the role a Kotlin `data class` plays, and for the identical reason: it's the safe, boilerplate-free default for anything used as a `Dictionary` key or `HashSet` element. A plain `struct`, notably, does **not** get this for free the way a `record struct` does — its default `Equals` uses slow reflection and it gets *no* generated `==` operator at all — which is precisely why the "Class Types" chapter recommends reaching for `record struct` rather than plain `struct` the moment equality matters to you.

## Arrays and Hash Tables — unchanged from the Kotlin guide's story

Everything the Kotlin guide establishes about arrays being a contiguous memory block with O(1) address-arithmetic access, and hash tables being an array of buckets addressed by a reduced hash code, applies to C# without modification — `int[]`, `Dictionary<K,V>`, and `HashSet<T>` are built on exactly the same underlying ideas as Kotlin's `IntArray`, `HashMap`, and `HashSet`. The one place C# arrays add something new: because C# lets you declare `struct` element types, an `array of struct` is genuinely one unbroken block of *inline data* (no per-element heap pointer indirection at all), where a Kotlin array of a data class is always an array of *pointers* to separately-heap-allocated objects. This is covered concretely, with the full collection type table, in [C# Collections](../chapter-06-csharp-collections/01-collection-types/).

---

[↑ Chapter Index](../)
