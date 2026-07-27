---
layout: default
title: "Language Features"
parent: "Idiomatic C#"
nav_order: 3
---

*Pattern matching, switch expressions, string interpolation, nullable reference types, tuples, and LINQ query syntax — the idioms that give C# code its Kotlin-like conciseness*

## Null Safety — Nullable Reference Types

Kotlin's `String?` vs `String` split has a direct C# parallel: **nullable reference types**, opted into per-project via `<Nullable>enable</Nullable>` (the default in modern project templates). Append `?` to a reference type — `string?` — to declare it may hold null; a bare `string` is treated as never null. The mechanism differs in one important way worth understanding precisely: **this is purely a compile-time, opt-in analysis feature in C#, not a runtime type distinction the way it is in Kotlin.** `string` and `string?` are exactly the same runtime type (`System.String`); the `?` only changes what warnings the compiler emits, not what the CLR enforces. In Kotlin, nullability is baked into the type system itself and enforced by the compiler unconditionally, with no opt-out short of a project-wide setting.

| Kotlin | C# | Notes |
| --- | --- | --- |
| `String` (non-null by type system) | `string` (non-null by convention, warnings only) | C# nullability is a compiler *warning*, not a hard type-system guarantee |
| `String?` | `string?` | Same intent, same `?` syntax |
| `?.` (safe call) | `?.` | Identical |
| `?:` (Elvis) | `??` (null-coalescing) | Same job, different symbol |
| `!!` (not-null assertion, throws) | `!` (null-forgiving operator) | **Different behaviour**, not just different syntax — see below |
| Smart cast after `if (x != null)` | Null-state analysis after `if (x is not null)` | Same idea: compiler tracks non-null after a check |

*Nullable annotations and null-state tracking*

```csharp
public sealed class Person(string firstName, string lastName)
{
    public string FirstName { get; } = firstName;
    public string? MiddleName { get; init; }     // nullable -- not everyone has one
    public string LastName { get; } = lastName;

    public override string ToString() => MiddleName is null
        ? $"{FirstName} {LastName}"
        : $"{FirstName} {MiddleName} {LastName}";
}
```

```kotlin
class Person(
    val firstName: String,
    val lastName: String,
    val middleName: String? = null
) {
    override fun toString() =
        if (middleName == null) "$firstName $lastName" else "$firstName $middleName $lastName"
}
```

> **Interview Tip:**
>
> The `!!` vs `!` difference is the one nullability detail worth memorizing precisely, because they look identical but behave differently. Kotlin's `!!` is a **runtime assertion** — it throws a `NullPointerException` immediately if the value is actually null. C#'s null-forgiving `!` is purely a **compile-time instruction to the analyzer**: "stop warning me, I know better" — it does absolutely nothing at runtime. If you're wrong and the value really is null, C#'s `!` doesn't throw on the spot; it just silently suppresses the warning, and you get an ordinary `NullReferenceException` later, at the point something actually dereferences the null — exactly the crash nullable reference types exist to help you avoid, just with the warning muted.

*The null-forgiving operator does nothing at runtime — unlike Kotlin's `!!`*

```csharp
string? maybeName = LookUpName("ada");
int length = maybeName!.Length;   // ! silences the warning; if maybeName IS null,
                                   // this throws a plain NullReferenceException here,
                                   // NOT at the '!' itself the way Kotlin's !! would.
```

Because nullable reference types are compile-time-only, C# has two documented "known pitfalls" with no real Kotlin parallel, both worth knowing: a `struct default` or `new()` leaves non-nullable reference *fields* holding `null` at runtime with **no warning** (structs don't run field initializers on `default`), and a freshly-allocated `array` of a non-nullable reference type starts every element as `null`, also with no warning. Kotlin's arrays and struct-like types can't produce this situation because Kotlin's null-safety is a hard runtime/type-system guarantee, not an opt-in static analysis pass.

## Pattern Matching

Pattern matching is where C# and Kotlin overlap almost completely in *intent* while diverging the most in *surface syntax* — C#'s pattern vocabulary is, if anything, richer than Kotlin's `is`/`when` combination, covering type tests, property destructuring, relational comparisons, and list shapes all through one unified `is`/`switch` grammar.

### is — type tests and null checks

*is — declaration pattern, null pattern, negation pattern*

```csharp
int? maybe = 12;
if (maybe is int number)
{
    Console.WriteLine($"has the value {number}");   // 'number' is smart-cast, usable here
}

string? message = ReadMessageOrDefault();
if (message is not null)
{
    Console.WriteLine(message);   // no ?. needed -- compiler knows it's non-null here
}
```

```kotlin
val maybe: Int? = 12
if (maybe != null) {
    println("has the value $maybe")
}

val message: String? = readMessageOrDefault()
if (message != null) {
    println(message)   // smart-cast to non-null String
}
```

### switch expressions — Kotlin's when, with a richer pattern grammar

*Property patterns, relational patterns, and case guards — no direct Kotlin equivalent for some of these*

```csharp
public readonly struct Point(int x, int y)
{
    public int X { get; } = x;
    public int Y { get; } = y;
}

static Point Transform(Point point) => point switch
{
    { X: 0, Y: 0 }                    => new Point(0, 0),
    { X: var x, Y: var y } when x < y => new Point(x + y, y),   // 'when' = case guard
    { X: var x, Y: var y } when x > y => new Point(x - y, y),
    { X: var x, Y: var y }            => new Point(2 * x, 2 * y),
};
```

**Property patterns** (`{ X: 0, Y: 0 }`, destructuring an object's properties directly inside a pattern) have no equally concise Kotlin equivalent — the nearest Kotlin gets is combining a type check with explicit property access in a `when` guard, which is noticeably more verbose. **Case guards** use the `when` keyword in C# — note this is a completely different use of the word `when` from Kotlin's `when` expression itself; in C#, `when` only ever means "additional boolean condition on this switch arm."

*List patterns — matching array/list shapes, richer than Kotlin's destructuring*

```csharp
int[] fib = [1, 1, 2, 3, 5];
Console.WriteLine(fib is [1, _, 2, ..]);       // true -- first is 1, third is 2, rest ignored
Console.WriteLine(fib is [.., 3, 5]);           // true -- ends with 3, 5
```

Kotlin has no direct equivalent of this list-shape pattern matching against arrays; the closest Kotlin gets is manual index checks or `destructuring` a fixed-size prefix (`val (a, b, c) = list`), which cannot express "starts with X, ends with Y, anything in between."

### Nonexhaustive switch expressions — a runtime, not compile-time, guarantee

If no arm matches, C# throws a `SwitchExpressionException` at runtime. The compiler *warns* (not errors) when a switch expression looks like it doesn't cover every case — this is the same non-hard-guarantee gap already flagged for sealed hierarchies in [OOP Foundations](../../chapter-02-oop-foundations/): Kotlin's exhaustive `when` over a `sealed` type is a compile *error* if you miss a case; C#'s equivalent is a compile *warning*, with the real enforcement deferred to a runtime exception if you ignore the warning and a case slips through.

## Tuples

C# tuples (`(int, string)`, or with names, `(int Count, string Label)`) are the direct parallel to Kotlin's `Pair`/`Triple`, but generalized to any arity and built directly into the language's syntax rather than being a pair of library classes.

*Tuples — return multiple values without a dedicated type*

```csharp
(int Min, int Max) FindMinMax(int[] input)
{
    var min = int.MaxValue;
    var max = int.MinValue;
    foreach (var i in input)
    {
        if (i < min) min = i;
        if (i > max) max = i;
    }
    return (min, max);
}

var (minimum, maximum) = FindMinMax([4, 7, 9]);
Console.WriteLine($"{minimum}..{maximum}");   // 4..9
```

```kotlin
fun findMinMax(input: IntArray): Pair<Int, Int> {
    var min = Int.MAX_VALUE
    var max = Int.MIN_VALUE
    for (i in input) {
        if (i < min) min = i
        if (i > max) max = i
    }
    return min to max
}
val (minimum, maximum) = findMinMax(intArrayOf(4, 7, 9))
```

| | Kotlin `Pair`/`Triple` | C# tuple |
| --- | --- | --- |
| Arity | Exactly 2 (`Pair`) or 3 (`Triple`) | Arbitrary — any number of elements |
| Field names | Fixed: `.first`, `.second` | Custom names (`.Min`, `.Max`) or default `.Item1`, `.Item2` |
| Underlying type | A real class (`kotlin.Pair`) | `System.ValueTuple` — a value type |
| Creation syntax | `1 to "one"`, `Triple(1, 2, 3)` | `(1, "one")` — built-in literal syntax |

A genuinely new capability with no Kotlin equivalent: C# lets you alias a tuple shape to a name with `using Range = (int Min, int Max);`, giving it a semantic name at the type level without promoting it all the way to a `record`. Kotlin has no tuple-type-aliasing feature at all, since Kotlin only has `Pair`/`Triple` rather than open-arity tuples to alias in the first place.

## LINQ — a first preview

LINQ (Language Integrated Query) is C#'s standard-library answer to Kotlin's collection operators (`filter`, `map`, `sortedBy`, and friends) and to Kotlin's `Sequence` lazy-evaluation model simultaneously — we cover it in full, including deferred execution and the complete operator-by-operator mapping, in [C# Collections](../../chapter-06-csharp-collections/02-linq-sequences-operations/). For now, the headline fact: LINQ comes in two interchangeable syntaxes, **method syntax** (a chain of extension methods — what you'll use 95% of the time, and what maps most directly onto Kotlin) and **query syntax** (a SQL-like `from ... where ... select` form with no Kotlin equivalent at all).

*Method syntax (the Kotlin-like form) vs query syntax (no Kotlin equivalent)*

```csharp
// Method syntax -- reads almost exactly like Kotlin's chain of operators
var honorRoll = students.Where(s => s.Gpa > 3.5).Select(s => s.Name);

// Query syntax -- same query, SQL-like grammar unique to C#
var honorRoll2 = from student in students
                  where student.Gpa > 3.5
                  select student.Name;
```

```kotlin
val honorRoll = students.filter { it.gpa > 3.5 }.map { it.name }
```

Both compile to the exact same method calls under the hood — query syntax is pure syntactic sugar over method syntax, chosen by convention and readability, never by capability.

---

← [Previous: Functions & Extensions](../02-functions-extensions/) · [↑ Chapter Index](../)
