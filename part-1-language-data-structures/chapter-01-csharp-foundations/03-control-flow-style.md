---
layout: default
title: "Control Flow & Style"
parent: "C# Foundations"
nav_order: 3
---

*if/switch/for/while/foreach, pattern-matching switch expressions, and C# coding-style conventions vs Kotlin's*

## Conditional Control Flow

### if / else / else if

Identical to Kotlin in every way but one: **`if` is a statement in C#, not an expression.** Kotlin's `if` returns a value directly, which is why Kotlin has no ternary operator. C#'s `if` never returns a value — you cannot write `var grade = if (score >= 90) "A" else "B"` in C#. Instead, C# keeps the classic **ternary conditional operator** (`condition ? whenTrue : whenFalse`) as the expression form, and separately offers `switch` *expressions* (below) for richer branching that does return a value.

*if as a statement only — no if-expression in C#*

```csharp
// As a statement -- same shape as Kotlin
if (score >= 90)
{
    grade = "A";
}
else if (score >= 80)
{
    grade = "B";
}
else
{
    grade = "C";
}

// C# has no if-expression. The ternary operator fills that role instead:
var grade = score >= 90 ? "A" : score >= 80 ? "B" : "C";
```

```kotlin
// Kotlin: if IS an expression, so there's no ternary operator at all
val grade = if (score >= 90) "A" else if (score >= 80) "B" else "C"
```

> **Interview Tip:**
>
> This is one of the cleanest "why does the other language have/lack X" questions between the two: Kotlin removed the ternary operator specifically *because* `if` already returns a value, making a separate ternary syntax redundant. C# kept `if` as a pure statement (matching C/C++/Java), so it still needs the ternary operator to express a one-line conditional value.

### switch — statement and expression

C#'s `switch` is Kotlin's `when`, but the two diverge in an interesting way: C# actually has **two** forms, a `switch` *statement* (block-based, closer to Java's switch, still supported for historical/imperative code) and a `switch` *expression* (introduced in C# 8, the one that behaves like Kotlin's `when` and returns a value). When people say "the modern C# `switch`," they usually mean the expression form.

*switch expression — the direct parallel to when*

```csharp
var label = numeric switch
{
    0 => "zero",
    1 or 2 or 10 => "one, two, or ten",      // multiple values -- 'or', not comma
    >= 5 and <= 9 => "between five and nine", // relational pattern, not a range literal
    _ => "something else",                    // discard pattern -- like Kotlin's else
};
```

```kotlin
// Kotlin equivalent
val label = when (numeric) {
    0 -> "zero"
    1, 2, 10 -> "one, two, or ten"
    in 5..9 -> "between five and nine"
    else -> "something else"
}
```

Two syntax differences worth internalizing because they trip people up constantly: C# uses `or`/`and` keywords where Kotlin uses a comma or a range (`in 5..9` becomes `>= 5 and <= 9` — C# has no range-literal pattern like Kotlin's `in x..y`, only relational pattern combinations), and C#'s discard `_` plays the same role as Kotlin's `else`. The full richness of C# pattern matching — property patterns, tuple patterns, type patterns, and `when` case guards (yes, C# also has a `when` keyword, used for a completely different purpose: guard clauses on a switch arm) — is covered in [Language Features](../../chapter-03-idiomatic-csharp/03-language-features/).

## Iterative Control Flow

### while and do/while

Line-for-line identical to Kotlin, including the same classic infinite-loop trap and the same fix.

*while — same trap, same fix*

```csharp
// INFINITE LOOP -- goals never changes
int goals = 0;
while (goals < 8)
{
    Console.WriteLine($"{goals} goals");
}

// FIXED
goals = 0;
while (goals < 8)
{
    Console.WriteLine($"{goals} goals");
    goals++;
}
```

`do { ... } while (condition);` also matches Kotlin's `do/while` exactly: the body runs at least once before the condition is ever checked, semicolon required after the `while (...)` in C#.

### for and foreach — Kotlin's `for` is split into two keywords

Kotlin has one `for` that iterates over ranges, arrays, and collections uniformly (`for (i in 1..5)`, `for (item in list)`). C# splits this into two distinct constructs: a C-style counted **`for`** loop with an explicit initializer/condition/increment, and a separate **`foreach`** for iterating any `IEnumerable<T>` (Kotlin's `Iterable<T>`). There is no C# equivalent of Kotlin's range-based `for (i in 1..5)` — the closest you get is a manually-counted `for`.

*for and foreach, vs Kotlin's unified for*

```csharp
for (int i = 1; i <= 5; i++) Console.WriteLine(i);      // 1 2 3 4 5
for (int i = 1; i < 5; i++) Console.WriteLine(i);        // 1 2 3 4 (excludes 5)
for (int i = 5; i >= 1; i--) Console.WriteLine(i);        // 5 4 3 2 1
for (int i = 0; i <= 10; i += 2) Console.WriteLine(i);    // 0 2 4 6 8 10

foreach (var item in list) Console.WriteLine(item);       // each element
foreach (var (index, item) in list.Select((v, i) => (i, v)))
    Console.WriteLine($"{index}: {item}");                // index + element, via LINQ
```

```kotlin
// Kotlin -- one construct handles ranges AND collections
for (i in 1..5) println(i)
for (i in 1 until 5) println(i)
for (i in 5 downTo 1) println(i)
for (i in 0..10 step 2) println(i)
for (item in list) println(item)
for ((index, item) in list.withIndex()) println("$index: $item")
```

The index+item pattern is the clearest illustration of the difference in philosophy: Kotlin has `withIndex()` built into the collection APIs for exactly this; C# reaches for LINQ's `.Select((v, i) => (i, v))` to manufacture the same pairing — one more sign that LINQ, covered in [C# Collections](../../chapter-06-csharp-collections/02-linq-sequences-operations/), is doing the job Kotlin splits between its collection operators and its `for` loop syntax.

## Comments

Identical to Kotlin, mechanically: `//` for single-line, `/* */` for multi-line (and yes, C# also allows nesting), and `/// ...` triple-slash **XML doc comments** in place of Kotlin's `/** ... */` KDoc — the same idea (structured, tool-processed documentation above a declaration), different comment marker and a different tag syntax (XML tags like `<param name="...">` and `<returns>` instead of KDoc's `@param`/`@return`).

*The three comment forms in C#*

```csharp
// Single-line: a quick note to the end of the line

/*
   Multi-line block comment.
   /* C# allows nesting these too. */
*/

/// <summary>
/// Filters tasks by their title and description.
/// </summary>
/// <param name="query">the text to search for (case-insensitive)</param>
/// <returns>the tasks whose title or description contains <paramref name="query"/></returns>
public static IEnumerable<Task> FilterBy(this IEnumerable<Task> tasks, string query) =>
    tasks.Where(t =>
        t.Title.Contains(query, StringComparison.OrdinalIgnoreCase) ||
        (t.Description?.Contains(query, StringComparison.OrdinalIgnoreCase) ?? false));
```

The same discipline from the Kotlin guide carries over unchanged: **comment the why, not the what**. A comment that restates the code (`// increment i` above `i++`) is noise in C# for exactly the same reason it's noise in Kotlin — it drifts out of date and adds nothing a good name wouldn't already say. Reserve comments for a non-obvious business rule, a workaround, or a deliberate trade-off.

## Indentation and Style

C# convention differs from Kotlin's in one concrete, immediately visible way: **brace placement**. The dominant C# style (and the one enforced by Visual Studio's default formatter and `dotnet format`) puts opening braces on their **own line** — "Allman style" — whereas Kotlin (following Java/K&R convention) puts the opening brace at the **end** of the declaration line.

*Allman braces (C# default) vs K&R braces (Kotlin default)*

```csharp
// C# -- opening brace on its own line
public class UpdateTaskUseCase
{
    private readonly ITaskRepository _repository;

    public UpdateTaskUseCase(ITaskRepository repository)
    {
        _repository = repository;
    }

    public void Invoke(TaskItem task, string title)
    {
        if (string.IsNullOrWhiteSpace(title))
            throw new ArgumentException("Title required");

        _repository.Insert(task with { Title = title });
    }
}
```

```kotlin
// Kotlin -- opening brace at the end of the declaration line
class UpdateTaskUseCase(
    private val repository: TaskRepository
) {
    suspend operator fun invoke(task: Task, title: String) {
        if (title.isBlank())
            throw IllegalArgumentException("Title required")
        repository.insert(task.copy(title = title))
    }
}
```

Indentation itself follows the same principle in both languages — four spaces per level is the convention in both ecosystems, and both rely on an automatic formatter (`dotnet format` for C#, ktlint or the IDE's reformat for Kotlin) so brace/indent style is never a matter for human debate or noisy diffs. Naming conventions are also worth flagging up front since they differ from Kotlin's in a way that shows up on every single page from here on: C# uses **PascalCase** for type names, method names, *and* public properties (`GetTaskById`, `FirstName`), where Kotlin uses PascalCase for types but **camelCase** for functions and properties (`getTaskById`, `firstName`). Private fields conventionally get a leading underscore in C# (`_repository`) rather than Kotlin's convention of a leading underscore only on a private *backing* property paired with a public exposed one.

> **Interview Tip:**
>
> Reading a C# file top to bottom, the naming-case difference is the single fastest way to tell you're not looking at Kotlin: `PascalCase` everywhere for anything public (types, methods, properties), `_camelCase` for private fields, `camelCase` for local variables and parameters. Kotlin's all-camelCase-except-types convention is the JVM-ecosystem norm; C#'s heavier use of PascalCase comes from .NET's own framework design guidelines, predating C# itself.

---

← [Previous: Variables & Operators](../02-variables-operators/) · [↑ Chapter Index](../)
