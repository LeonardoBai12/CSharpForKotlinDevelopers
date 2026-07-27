---
layout: default
title: "Functions & Extensions"
parent: "Idiomatic C#"
nav_order: 2
---

*Local functions, extension methods, lambdas and delegates, and optional/named/params arguments, compared with Kotlin functions, extension functions, and lambdas with receivers*

## Local Functions

C# local functions are essentially identical to Kotlin's — a function declared inside another function, scoped to it, able to capture the enclosing method's variables. The syntax differences are cosmetic; the *why* is the same in both languages: keep a small helper next to the one place that uses it, instead of polluting the class with a private method that's only ever meaningful in one context.

*Local functions — same idea, C# syntax*

```csharp
public IEnumerable<int> GetEvenSquares(int limit)
{
    return Iterate();

    IEnumerable<int> Iterate()   // local function, captures 'limit'
    {
        for (int i = 0; i <= limit; i++)
        {
            if (i % 2 == 0) yield return i * i;
        }
    }
}
```

```kotlin
fun getEvenSquares(limit: Int): List<Int> {
    fun iterate(): List<Int> =
        (0..limit).filter { it % 2 == 0 }.map { it * it }
    return iterate()
}
```

One genuine capability difference: C# local functions can be marked `static` (added in C# 8), which forbids them from capturing any enclosing variable — a compiler-enforced guarantee that the local function allocates no closure at all. Kotlin has no equivalent opt-out; every Kotlin local function can capture its environment, full stop, and whether that allocates depends on inlining (see the `inline` note below), not on an explicit static-vs-not choice you make yourself.

## Lambdas, Delegates, and Func/Action

Kotlin lambdas are backed by function types (`(Int) -> String`) that are ultimately just interfaces with an `invoke` method. C# has an analogous but more explicit story: a **delegate** is a type-safe reference to a method, and the two generic delegate families `Func<...>` and `Action<...>` play the role Kotlin's function types play everywhere.

| Kotlin | C# | Shape |
| --- | --- | --- |
| `(Int) -> String` | `Func<int, string>` | Takes int, **returns** string |
| `() -> Unit` | `Action` | Takes nothing, returns nothing |
| `(Int, Int) -> Unit` | `Action<int, int>` | Takes two ints, returns nothing |
| Custom function type/typealias | Custom `delegate` declaration | Named, reusable signature |

*Lambdas as arguments — Func/Action vs Kotlin function types*

```csharp
List<int> numbers = [1, 2, 3, 4, 5];
var doubled = numbers.Select(x => x * 2).ToList();       // Func<int,int> inferred

void Register(Action<string> onClick) { /* ... */ }
Register(name => Console.WriteLine($"Clicked {name}"));
```

```kotlin
val numbers = listOf(1, 2, 3, 4, 5)
val doubled = numbers.map { it * 2 }

fun register(onClick: (String) -> Unit) { /* ... */ }
register { name -> println("Clicked $name") }
```

You can also declare a **named delegate type** in C# — closer to Kotlin's `typealias ClickHandler = (View) -> Unit` than to an anonymous `Func`/`Action`, and the idiomatic choice when the signature is domain-meaningful and reused across a codebase (Unity's `UnityAction` is exactly this).

*A named delegate — the direct parallel to a Kotlin function-type typealias*

```csharp
public delegate void ClickHandler(View view);

public void Register(string id, ClickHandler onClick) { /* ... */ }
```

## Optional, Named, and params Arguments

Kotlin's default parameter values and named arguments have a near-exact C# counterpart, syntax aside. C#'s `params` keyword (variadic parameters) matches Kotlin's `vararg`.

*Default values, named arguments, and variadic parameters*

```csharp
void Greet(string name, string greeting = "Hello", bool shout = false)
{
    var message = $"{greeting}, {name}!";
    Console.WriteLine(shout ? message.ToUpper() : message);
}

Greet("Leo");                                  // uses both defaults
Greet("Leo", shout: true);                     // named argument, skips 'greeting'
Greet(name: "Leo", greeting: "Hey");            // named, any order

void Sum(params int[] numbers) => Console.WriteLine(numbers.Sum());
Sum(1, 2, 3, 4);                                // params -- like Kotlin's vararg
```

```kotlin
fun greet(name: String, greeting: String = "Hello", shout: Boolean = false) {
    val message = "$greeting, $name!"
    println(if (shout) message.uppercase() else message)
}
greet("Leo")
greet("Leo", shout = true)
greet(name = "Leo", greeting = "Hey")

fun sum(vararg numbers: Int) = println(numbers.sum())
sum(1, 2, 3, 4)
```

## inline — a much narrower feature in C# than in Kotlin

Kotlin's `inline` is a load-bearing, everyday keyword: it eliminates lambda-object allocation for higher-order functions and, crucially, unlocks `reified` type parameters. C# has an `[MethodImpl(MethodImplOptions.AggressiveInlining)]` attribute, but it is a *hint* to the JIT compiler about inlining the method body for performance, not a language feature that changes what you can express — it does **not** unlock anything like `reified` generics, and the JIT is free to ignore it. There is no C# equivalent of Kotlin's `inline fun <reified T>` pattern at all; C# generics use runtime type information (`typeof(T)`) rather than compile-time erasure, so the *problem* `reified` solves in Kotlin (type erasure) mostly doesn't exist in C# to begin with — but neither does the specific mechanism.

> **Interview Tip:**
>
> Don't go looking for a C# `inline` keyword that mirrors Kotlin's — it doesn't exist as a language feature you opt into for lambda-allocation-elimination or generic reification. If someone asks "how do I write a reified generic function in C#," the honest answer is: you generally don't need to, because C# generics already retain full type information at runtime via `typeof(T)`, unlike Kotlin/JVM generics which erase it.

## Extension Methods

Extension methods are Kotlin's extension functions, closely enough that most code translates almost mechanically. Both let you "add" a method to a type you don't own — a framework class, a built-in type — without modifying it or inheriting from it, and both are resolved statically (no true virtual dispatch, and no access to private members of the extended type).

*Extension methods — near 1:1 with Kotlin extension functions*

```csharp
public static class StringExtensions
{
    public static bool IsValidEmail(this string value) =>
        value.Contains('@') && value.Contains('.');
}

bool ok = "a@b.com".IsValidEmail();    // true
```

```kotlin
fun String.isValidEmail(): Boolean = contains("@") && contains(".")
"a@b.com".isValidEmail()    // true
```

The mechanical difference: Kotlin declares an extension as `fun ReceiverType.methodName(...)` directly; C# declares a regular `static` method inside a `static class`, with the receiver marked by a `this` modifier on its **first parameter**. As of C# 14, there's also a newer `extension(Type receiver) { ... }` block syntax that groups several extension members (including extension *properties*, which Kotlin also supports via `val String.lastChar get() = ...`) under one declaration — closer in spirit to Kotlin's per-type extension block feel, though still compiled to the same static-method-under-the-hood mechanism.

*Extension property — same idea as Kotlin's, C# 14 block syntax*

```csharp
public static class StringExtensions
{
    extension(string value)
    {
        public char LastChar => value[^1];   // extension property
    }
}
```

One genuine extra capability C# has that Kotlin doesn't: a **`ref` extension method** can mutate the struct it extends in place, by taking the receiver `ref`. Because Kotlin has no value types you can define yourself, this scenario — "I want an extension that actually mutates the caller's struct" — simply doesn't arise in Kotlin.

*ref extension method — mutates the struct in place, no Kotlin equivalent*

```csharp
public static class IntExtensions
{
    public static void Increment(this ref int number) => number++;
}

int x = 1;
x.Increment();
Console.WriteLine(x);   // 2 -- the caller's variable was mutated directly
```

LINQ — covered fully in [C# Collections](../../chapter-06-csharp-collections/02-linq-sequences-operations/) — is itself just a very large, standard-library set of extension methods on `IEnumerable<T>` (`Where`, `Select`, `OrderBy`, and so on), exactly mirroring how Kotlin's collection operators (`filter`, `map`, `sortedBy`) are themselves extension functions on `Iterable<T>`.

## Scope Functions — a real gap: C# has no `let`/`apply`/`run`/`also`/`with`

This is worth stating plainly rather than papering over: **C# has no direct equivalent of Kotlin's five scope functions.** There is no `apply`-style "configure this object and return it," no `let`-style "run this block only if non-null and use the result." C# reaches for different, more conventional tools to cover the same ground:

| Kotlin scope function | What it does | Closest C# equivalent |
| --- | --- | --- |
| `apply` | Configure an object, return the same object | Object initializer syntax: `new Foo { A = 1, B = 2 }` |
| `also` | Side effect, return the object unchanged | A plain statement, or a chained `.Tap()`-style extension you write yourself |
| `let` | Null-safe transform on a value | `?.` combined with a local, or pattern matching (`is` / `switch`) |
| `run` | Compute a result using the receiver | A local function, or just inline code — no receiver-scoping sugar |
| `with` | Group calls on one object | Just call the methods directly on the variable; C#'s `with` keyword means something else entirely (record copying — see [Class Types](../01-class-types/)) |

*Object initializers cover most of `apply`'s everyday use*

```csharp
var intent = new Intent(this, typeof(DetailActivity))
{
    Flags = ActivityFlags.NewTask,
};
intent.PutExtra("id", id);
```

```kotlin
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("id", id)
    flags = Intent.FLAG_ACTIVITY_NEW_TASK
}
```

> **Key Insight:**
>
> This is a place where Kotlin code, translated too literally, produces awkward C# — chaining a home-grown `.Also(x => ...)` extension everywhere to imitate Kotlin's `also` is a common but non-idiomatic habit for newcomers. Idiomatic C# leans on object initializers, plain sequential statements, and (for the null-safe-transform case `let` covers) the `?.` operator directly, rather than trying to reconstruct Kotlin's scope-function vocabulary term-for-term.

## Delegation with `by` — no C# keyword, covered by properties instead

Kotlin's property delegation (`by lazy { }`, `by Delegates.observable`) also has no single C# keyword. The closest built-in match for `by lazy` is .NET's `Lazy<T>` class — a real, if less syntactically elegant, parallel: both defer computation to first access and are thread-safe by default.

*Lazy<T> — the closest thing to `by lazy`*

```csharp
private readonly Lazy<Config> _config = new(() => LoadExpensiveConfig());
public Config Config => _config.Value;   // computed once, on first .Value access
```

```kotlin
val config: Config by lazy { loadExpensiveConfig() }
```

For Kotlin's `by Delegates.observable` (react to every property change), C# again has no delegation keyword — you write a custom property with logic in its `set` accessor instead (see [Class Types](../01-class-types/) and the field-backed-property `field` keyword introduced in recent C#). There is no C# feature that corresponds to Kotlin's *class* delegation (`class Repository(logger: Logger) : Logger by logger`) either; as covered in [OOP Foundations](../../chapter-02-oop-foundations/), you forward each interface member by hand.

---

← [Previous: Class Types](../01-class-types/) · [↑ Chapter Index](../) · [Next: Language Features →](../03-language-features/)
