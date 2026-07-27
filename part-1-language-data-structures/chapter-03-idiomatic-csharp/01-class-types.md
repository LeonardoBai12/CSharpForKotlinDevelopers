---
layout: default
title: "Class Types"
parent: "Idiomatic C#"
nav_order: 1
---

*class, struct, record, interface, and enum — including the C#-only struct/record split that has no single Kotlin analogue — compared against Kotlin's class/data class/sealed class/object/enum class*

This chapter is where C# stops looking like "Kotlin with different keywords" and starts making its own decisions. The headline difference — `struct` — has no Kotlin equivalent at all, and it changes how you should think about small, frequently-copied data from the ground up. We take each construct in turn, always starting from its Kotlin counterpart.

## class

A C# `class` is a reference type, exactly like a Kotlin `class` — allocated on the heap, passed and assigned by reference, compared by reference by default. Nothing to translate here beyond syntax.

*class — same semantics as Kotlin*

```csharp
public class User
{
    public string Id { get; }
    public string Name { get; }
    public int Age { get; }

    public User(string id, string name, int age)
    {
        Id = id; Name = name; Age = age;
    }
}
```

## struct — the construct Kotlin doesn't have

A `struct` looks like a class syntactically but is a **value type**: instances are (typically) stack-allocated or inlined into whatever contains them, and assignment **copies the whole value** rather than copying a reference. There is no Kotlin type that behaves this way — Kotlin's `Int`, `Boolean`, and friends get special compiler treatment to avoid allocation, but you cannot declare your own value type in Kotlin. In C#, you can, and it's a normal, everyday tool.

**Why use it:** for small, immutable, self-contained data where copy semantics are actually what you want and where avoiding a heap allocation matters — a 2D point, a color, a money amount, a frame's worth of physics data in a game loop. **Why not:** structs are expensive to copy if they're large (every assignment, every parameter pass copies the whole thing), and passing one where a reference was expected is a classic source of "why didn't my mutation stick" bugs, covered in full in [Memory & Hashing Fundamentals](../../chapter-04-memory-hashing/).

*struct — copied by value, no Kotlin equivalent*

```csharp
public struct Point
{
    public int X;
    public int Y;
}

var a = new Point { X = 1, Y = 2 };
var b = a;              // COPIES the entire struct -- b is independent of a
b.X = 99;
Console.WriteLine(a.X); // 1 -- 'a' is untouched; with a class this would be 99
```

> **Interview Tip:**
>
> The single most Unity-relevant fact in this entire chapter: `Vector3`, `Quaternion`, `Color`, and most of Unity's math types are `struct`s. That's precisely why you can't do `transform.position.x = 5` in Unity — `position` returns a *copy* of the struct, so mutating that copy does nothing to the real transform. You must read the whole struct out, modify the copy, and write the whole struct back: `var p = transform.position; p.x = 5; transform.position = p;`. This single gotcha trips up nearly every developer's first week with Unity, and it's a direct, unavoidable consequence of `struct` being a value type.

## record — the closest thing to data class, but not a 1:1 match

A `record` is Kotlin's `data class`, but with a twist that has no Kotlin parallel: **`record` is a modifier you can apply to either a `class` or a `struct`.** `record class` (or just `record`) is a reference type with generated value equality; `record struct` is a value type with the same generated equality. Kotlin's `data class` is *always* a reference type (a class) — Kotlin has no value-type data class, so the `record struct` half of this feature is genuinely new territory.

**Why use it:** for any type whose purpose is holding data, exactly the same motivation as `data class` — auto-generated `Equals`, `GetHashCode`, a readable `ToString`, and non-destructive "copy with changes" via `with`.

*record — auto-generated equality, ToString, and non-destructive mutation*

```csharp
public record User(string Id, string Name, int Age);

var a = new User("1", "Leo", 30);
var b = new User("1", "Leo", 30);
Console.WriteLine(a == b);    // true -- structural equality, not reference
Console.WriteLine(a);          // User { Id = 1, Name = Leo, Age = 30 }

// with -- create a modified clone without mutating the original
var older = a with { Age = 31 };
```

```kotlin
// The Kotlin data class this mirrors:
data class User(val id: String, val name: String, val age: Int)
val a = User("1", "Leo", 30)
val older = a.copy(age = 31)
```

| | Kotlin `data class` | C# `record` (class) | C# `record struct` |
| --- | --- | --- | --- |
| Underlying kind | Reference type (always) | Reference type | Value type |
| Generated equality | Yes | Yes | Yes |
| Generated `ToString` | Yes | Yes | Yes |
| Copy syntax | `.copy(prop = x)` | `with { Prop = x }` | `with { Prop = x }` |
| Assignment semantics | Reference copy | Reference copy | Value copy |
| Destructuring | `componentN()` | `Deconstruct()` (auto-generated for positional records) | `Deconstruct()` |
| Can inherit | Yes (if `open`) | Yes (`record` from `record`) | No (structs can't inherit) |

**Deciding which to reach for:** use `record class` for anything you'd have written as a Kotlin `data class` without a second thought — the majority case. Reach for `record struct` specifically when the data is small (a handful of primitive fields) and gets created/copied very frequently — a coordinate, an RGBA color, a small DTO passed through a hot loop — the same profile of situation that would make you reach for plain `struct` above, just with equality/ToString thrown in for free.

*record struct — value-type record, no Kotlin equivalent whatsoever*

```csharp
public readonly record struct Coordinate(double Latitude, double Longitude);

var home = new Coordinate(47.6062, -122.3321);
var copy = home;               // value copy, not a shared reference
Console.WriteLine(home == copy); // true -- value equality, generated for you
```

> **Key Insight:**
>
> When someone asks "what's the C# equivalent of a Kotlin data class," the honest answer is "usually `record`, but check whether you actually want value-copy semantics first" — because unlike Kotlin, where that question never comes up (there's only one kind of data class), C# makes you choose reference or value semantics *at the same time* you choose to opt into data-class-style equality. That's the real shape of the "record vs data class" gap the SOLID e-book and Microsoft's own docs flag explicitly.

## interface — with one real addition over Kotlin's

Interfaces work the same way conceptually — pure contracts, multiple implementation. C# interfaces additionally support **default method bodies** (a method implemented directly in the interface, used when a conforming type doesn't override it) — narrowing a gap that used to favor Kotlin, whose interfaces have supported this for longer. C# also allows interfaces to declare `static` members and even static abstract members (used for generic math), which Kotlin interfaces cannot do at all.

*interface — same contract idea, C#'s extra default-method capability*

```csharp
public interface ILogger
{
    void Log(string message);

    // Default method body -- callers get this unless they override it
    void LogError(string message) => Log($"ERROR: {message}");
}
```

## enum — same idea, less power than Kotlin's enum class

A C# `enum` is a fixed set of named integer constants — this is the *narrower* half of Kotlin's `enum class`. Kotlin lets each enum constant carry its own data and override methods per-constant; a plain C# `enum` cannot — it is purely a named integer (or other integral type). To get Kotlin's richer per-constant data/behaviour in C#, you reach for a different pattern entirely: a `sealed`/`abstract class` (or `record` hierarchy) with one instance per "constant," which is considerably more ceremony than Kotlin needs for the same thing.

*enum — flat, integer-backed, no per-constant data*

```csharp
public enum Priority
{
    Low = 1,
    Medium = 5,
    High = 10,
}

var p = Priority.High;
int weight = (int)p;              // 10 -- explicit cast to get the backing value
bool urgent = p == Priority.High; // no methods on the enum itself
```

```kotlin
// Kotlin: the SAME set of constants, but each can carry data AND behaviour
enum class Priority(val weight: Int) {
    LOW(1), MEDIUM(5), HIGH(10);
    fun isUrgent() = weight >= 10
}
Priority.HIGH.isUrgent()   // true -- not possible on a plain C# enum
```

To reach Kotlin's `isUrgent()`-on-the-constant-itself capability in C#, you'd write an extension method operating on the enum (see [Functions & Extensions](../02-functions-extensions/)) — functionally similar, but the logic lives outside the type rather than on each constant.

## static class — C#'s answer to object and companion object

Kotlin's `object` (a language-level singleton) and `companion object` (static-like members tied to a class) have no direct one-to-one C# keyword. Instead, C# gives you `static class` — a class that can never be instantiated and holds only `static` members — plus, for a true runtime singleton *instance* (not just static members), you write the [Singleton design pattern](../../../part-5-design-architecture/chapter-19-design-patterns-architecture/01-creational-patterns/) by hand.

*static class and static members — no object/companion object keyword*

```csharp
public static class Analytics       // stateless utility -- Kotlin's `object` use case
{
    public static void Track(string eventName) { /* ... */ }
}
Analytics.Track("screen_view");

public class User
{
    private User(string id) => Id = id;
    public string Id { get; }

    public const string Table = "users";        // Kotlin's companion object constant
    public static User Create(string id) => new User(id);  // companion factory function
}
User.Create("42");
```

| Kotlin | C# | Notes |
| --- | --- | --- |
| `object` (singleton instance) | Singleton pattern (hand-written) | No language keyword; see [Singleton pattern](../../../part-5-design-architecture/chapter-19-design-patterns-architecture/01-creational-patterns/) |
| `companion object` members | `static` members directly on the class | No nested companion object concept |

## typealias vs `using` alias

C#'s `using Alias = SomeLongTypeName;` directive does exactly what Kotlin's `typealias` does — a compile-time-only synonym, zero runtime cost, zero type safety (the alias and the underlying type remain fully interchangeable). As of recent C# versions, `using` aliases can even target tuple types (`using Range = (int Min, int Max);` — see [C# Collections](../../chapter-06-csharp-collections/02-linq-sequences-operations/)), which Kotlin's `typealias` handles equally well for `Pair`.

## Nested vs inner — C# defaults to Kotlin's *safer* option

C# nested types have no implicit reference to their containing instance by default — matching Kotlin's default *nested* class, not Kotlin's *inner* class. To get an implicit outer-instance reference in C#, you make the nested type **non-static within a non-static outer context** and explicitly capture the outer instance — there's no single `inner` keyword; you wire it up yourself, usually by passing the outer instance into the nested type's constructor. Practically, this means the classic Android "inner class silently leaks the outer Activity" hazard is much less of an ambient trap in C# — you have to go out of your way to create that reference, rather than opting in with one keyword.

---

[↑ Chapter Index](../) · [Next: Functions & Extensions →](../02-functions-extensions/)
