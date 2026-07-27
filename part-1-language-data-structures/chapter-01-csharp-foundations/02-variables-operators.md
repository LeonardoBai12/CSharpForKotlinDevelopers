---
layout: default
title: "Variables & Operators"
parent: "C# Foundations"
nav_order: 2
---

*var/const/readonly, operators, string interpolation vs Kotlin templates, and operator overloading*

## Variables

### var — inferred, reassignable

C#'s `var` looks identical to Kotlin's, but means something closer to Kotlin's `var` *plus* type inference — it is not a separate mutability keyword, just a request for the compiler to infer the type. Once declared, the variable is reassignable, same as Kotlin's `var`.

*var — type inferred, reassignable*

```csharp
var name = "My Name";              // inferred as string
string lastName = "My Surname";    // type stated explicitly
int? height = null;                // nullable value type

name = "Another name";             // OK -- reassignable
height = 170;
height = null;
```

> **Interview Tip:**
>
> This is the single most disorienting naming collision between the two languages: Kotlin's `var` means *mutable*; C#'s `var` means *infer the type* and says nothing about mutability — a `var` in C# is reassignable by default, exactly like a plain declared-type local. To get Kotlin's `val` behavior in C#, you reach for a completely different keyword: `const` or `readonly` (below), not `var`.

### The immutability story: const vs readonly

Kotlin has one keyword for "cannot be reassigned" — `val` — used identically for a local variable, a class property, or a compile-time constant. C# splits this into two distinct keywords depending on **when** the value is fixed, because it has no single umbrella like `val`.

**const** fixes the value at *compile time*. It must be a literal or another `const`, evaluated by the compiler, and it cannot depend on anything computed at runtime — no calling a function, no reading another variable's current value.

**readonly** fixes the value at *runtime*, exactly once — set either inline or inside a constructor, and never reassigned after that. This is the field-level equivalent of a `val` that's computed in an `init` block in Kotlin.

*const vs readonly*

```csharp
const double Pi = 3.14159;             // fixed at compile time, must be a literal
const string AppName = "MyApp";        // OK -- string literal

class Account
{
    public readonly string Id;         // fixed once, at runtime, in the constructor
    public readonly DateTime CreatedAt = DateTime.Now;  // also OK -- runtime value

    public Account(string id)
    {
        Id = id;                       // allowed -- still inside the constructor
    }
}
```

| | Kotlin | C# |
| --- | --- | --- |
| Compile-time constant | `const val` (top-level or companion object only) | `const` |
| Runtime-fixed, set once | `val` | `readonly` (fields) / `get`-only property (below) |
| Reassignable | `var` | `var`/any declared type without `readonly`/`const` |

For a local variable inside a method — the everyday case, not a class field — C# has no local equivalent of `readonly`; a plain declared or `var` local is always reassignable, so the closest available discipline is simply *choosing* not to reassign it, the same way you'd choose not to reassign a Kotlin `var` even though the compiler would let you. This is a real asymmetry: Kotlin's compiler enforces "no reassignment" for locals via `val`; C#'s doesn't have a local-scope keyword for it at all.

## Operators

### Assignment and arithmetic

Identical to Kotlin: `=` assigns, and `+`, `-`, `*`, `/`, `%` perform arithmetic with the same standard precedence.

### Augmented assignment

Also identical, symbol-for-symbol.

| Operator | Meaning | Equivalent to |
| --- | --- | --- |
| `a += b` | Add and assign | `a = a + b` |
| `a -= b` | Subtract and assign | `a = a - b` |
| `a *= b` | Multiply and assign | `a = a * b` |
| `a /= b` | Divide and assign | `a = a / b` |
| `a %= b` | Modulo and assign | `a = a % b` |
| `a++` | Increment | `a = a + 1` |
| `a--` | Decrement | `a = a - 1` |

### Relational and logical

Also a straight match: `<`, `<=`, `>`, `>=`, `!=`, `==` for comparison; `&&` (AND), `||` (OR), `!` (NOT) for logic, both short-circuiting exactly as in Kotlin. The one difference is Kotlin's `in`/`!in` (containment) — C# has no infix `in` operator for membership; you call `.Contains()` instead, or use a `switch`/`is` pattern for ranges (see [Control Flow & Style](../03-control-flow-style/)).

*Logical operators*

```csharp
bool condition = true;

bool lie = !condition;          // false
bool a = true && false;         // false
bool b = true || false;         // true
```

### Operator overloading — a real difference in *how much* you can overload

Kotlin lets you overload a fixed, curated set of operators by implementing specially-named functions (`plus`, `times`, `compareTo`, and so on). C# supports the same idea — implement a `static` method named `operator +`, `operator ==`, etc. — but with a wider surface: C# additionally lets you overload **true/false operators**, define custom **implicit and explicit conversions** between your own types (`public static implicit operator Money(int amount)`), and — as of recent C# versions — overload operators for **generic math** via interfaces. The mechanism differs syntactically (a `static operator` method vs. a member function named after the operator), but the intent — types that respond naturally to `+`, `==`, `<`, and so on — is the same.

*Operator overloading*

```csharp
public readonly struct Vec
{
    public int X { get; }
    public int Y { get; }
    public Vec(int x, int y) { X = x; Y = y; }

    public static Vec operator +(Vec a, Vec b) => new Vec(a.X + b.X, a.Y + b.Y);
}

var sum = new Vec(1, 2) + new Vec(3, 4);   // Vec { X = 4, Y = 6 }
```

```kotlin
// The Kotlin equivalent from the Kotlin guide, for comparison:
data class Vec(val x: Int, val y: Int) {
    operator fun plus(o: Vec) = Vec(x + o.x, y + o.y)
}
```

## String Interpolation

Kotlin templates (`"Hello, $name"` / `"Total: ${a + b}"`) and C# interpolated strings (`$"Hello, {name}"` / `$"Total: {a + b}"`) do the exact same job with a different marker: Kotlin puts `$` in front of the *expression*; C# puts a single `$` in front of the *whole string literal*, then uses `{ }` around every embedded expression — even a single variable needs the braces, unlike Kotlin's bare `$name` shorthand.

*String interpolation, side by side*

```csharp
// C#
var message = $"Hello, {name}! Count: {count}";
```

```kotlin
// Kotlin
val message = "Hello, $name! Count: $count"       // bare $name works for simple names
val message2 = "Total: ${a + b}"                   // braces required for expressions
```

C# additionally supports a `{expr,width:format}` syntax inside the braces for alignment and formatting (e.g. `{price:C}` formats a `decimal` as currency, `{value,10}` right-pads to width 10) — a richer, built-in formatting mini-language that Kotlin's plain template strings don't have; in Kotlin you'd reach for `String.format(...)` or a manual `.toString()` call instead.

*Format specifiers — no direct Kotlin equivalent*

```csharp
Console.WriteLine($"{price:C}");        // "$19.99" -- currency format
Console.WriteLine($"{value,10:F2}");    // right-aligned, 2 decimal places
```

---

[↑ Chapter Index](../) · [Next: Control Flow & Style →](../03-control-flow-style/)
