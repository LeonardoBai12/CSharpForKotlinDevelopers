---
layout: default
title: "Language Basics"
parent: "C# Foundations"
nav_order: 1
---

*Programming and algorithms recap, the CLR/JIT compilation model vs the JVM/ART, C#'s built-in data types, and how they map onto Kotlin's*

If you're reading this, you already know how to program — you think in algorithms, you already understand what a compiler does, and you've spent real time inside the JVM/ART world. This chapter does not re-teach any of that. Its only job is translation: same concepts, C#'s names and machinery for them. We start with where C# code goes before it runs, then walk through its built-in types, side by side with the Kotlin types you already reach for.

## Where C# Code Goes

You already know the shape of this story from Kotlin: source is translated into an intermediate form, and a runtime executes that intermediate form, JIT-compiling hot paths to native machine code. C# tells the same story with different names for each stage.

Kotlin source compiles to **JVM bytecode** (`.class` files), which the JVM — or, on Android, **ART** — interprets and JIT/AOT-compiles to the CPU's native instructions. C# source compiles to an intermediate language called **CIL** (Common Intermediate Language, also called MSIL or just IL), packaged into an **assembly** (a `.dll` or `.exe`). The **CLR** (Common Language Runtime) then loads that assembly and JIT-compiles its IL to native code as it runs — the direct structural counterpart of the JVM.

| Stage | Kotlin/JVM | C#/.NET |
| --- | --- | --- |
| Source file | `.kt` | `.cs` |
| Compiler | `kotlinc` | `csc` / Roslyn (via `dotnet build`) |
| Intermediate form | JVM bytecode (`.class`) | CIL (packaged in a `.dll`/`.exe` assembly) |
| Runtime | JVM (desktop/server) or ART (Android) | CLR (desktop/server) or Mono/IL2CPP (Unity) |
| Execution strategy | Interpret + JIT, or AOT (Android's ART) | JIT by default; AOT available (`ReadyToRun`, Native AOT, IL2CPP) |

> **Key Insight:**
>
> The parallel is close enough that most of what you already know about "why does my Kotlin code behave differently in debug vs release" transfers directly: JIT compilation means early calls to a method run interpreted or lightly optimized, and the runtime promotes hot methods to more aggressive native code the more they run — true of both the JVM and the CLR. The one place this genuinely diverges is Unity, covered in [Part IV](../../../part-4-unity-application/): Unity ships **Mono** (a JIT, like the CLR) on some platforms and **IL2CPP** — which cross-compiles CIL to C++ and then to native code *ahead of time* — on others (notably iOS, consoles, and most release builds). There is no Kotlin equivalent to IL2CPP; ART's AOT/JIT hybrid is the closest analogue.

Just like Kotlin can target the JVM, JavaScript (Kotlin/JS), or native code (Kotlin/Native) from one source language, C# targets multiple runtimes from one CIL representation: the **.NET runtime** (cross-platform, what ASP.NET/console/desktop apps use), and Unity's Mono/IL2CPP. The language is the same wherever it runs; what changes is which runtime executes the IL and how aggressively it's compiled ahead of time.

## Built-In Data Types

C# organizes its built-in types the same way Kotlin does — numeric, textual, boolean — but with one structural difference that has no Kotlin equivalent and matters immediately: **every built-in C# type you're about to see is a `struct`**, a value type, not a class. We cover what that means precisely in [Memory & Hashing Fundamentals](../../chapter-04-memory-hashing/); for now, treat it as: these types are copied by value, and (unlike Kotlin's `Int`, `Double`, etc., which the compiler *also* treats specially to avoid allocation, but which are still nominally classes) there is a real, named type category, `struct`, that they belong to and that you yourself can use.

### Numeric

| C# type | Kotlin equivalent | Represents |
| --- | --- | --- |
| `int` | `Int` | 32-bit signed integer |
| `long` | `Long` | 64-bit signed integer (`42L` in both languages) |
| `float` | `Float` | 32-bit floating point (`3.14f` in both) |
| `double` | `Double` | 64-bit floating point |
| `decimal` | — (no built-in equivalent) | 128-bit high-precision decimal, for money/financial math |
| `byte` / `sbyte` | `UByte` / `Byte` | 8-bit unsigned/signed integer |
| `short` | `Short` | 16-bit signed integer |
| `uint`, `ulong`, `ushort` | `UInt`, `ULong`, `UShort` | Unsigned variants |

`decimal` is worth calling out on its own: Kotlin has no built-in equivalent (you'd reach for `java.math.BigDecimal`), but C# bakes a 128-bit decimal type directly into the language, specifically to avoid the rounding errors `double`/`float` introduce in financial calculations. If you're tracking currency or any value where `0.1 + 0.2 == 0.3` must hold exactly, `decimal` is the type, not `double`.

*Numeric types*

```csharp
int count = 42;
long bigNumber = 1234567890123L;
double pi = 3.14159;
float ratio = 0.5f;
decimal price = 19.99m;   // 'm' suffix -- exact decimal arithmetic, no float rounding error
```

### Textual

**char** represents a single UTF-16 character, exactly like Kotlin's `Char` — `'a'` with single quotes. **string** represents a sequence of characters, exactly like Kotlin's `String` — `"Hello, world!"` with double quotes. The single-quote/double-quote distinction is identical in both languages, and so is the underlying representation: a C# `string` is, like a Kotlin `String`, an immutable sequence of UTF-16 code units.

### Boolean

**bool** holds `true` or `false` — same concept as Kotlin's `Boolean`, just lowercase like every other built-in type name in C# (`int`, `string`, `bool`, all lowercase; contrast with Kotlin's `Int`, `String`, `Boolean`, all capitalized). This is a small but constant visual tell that you're reading C#.

### The full picture

| Kotlin | C# |
| --- | --- |
| `Int` | `int` |
| `Long` | `long` |
| `Double` | `double` |
| `Float` | `float` |
| `Byte` | `sbyte` |
| `UByte` | `byte` |
| `Short` | `short` |
| `Char` | `char` |
| `String` | `string` |
| `Boolean` | `bool` |
| — | `decimal` (no Kotlin equivalent) |

> **Interview Tip:**
>
> A recurring naming gotcha: Kotlin's `Byte` is *signed* (-128 to 127) and its unsigned counterpart is the separately-opt-in `UByte`. C#'s `byte` is *unsigned* (0 to 255) by default, and its signed counterpart is `sbyte`. If you're translating byte-manipulation code between the two languages, check the sign — `byte` in C# is not `Byte` in Kotlin, it's `UByte`.

Every one of these type names (`int`, `string`, `bool`, and so on) is actually just an alias — a keyword shorthand — for a type in the `System` namespace: `int` is `System.Int32`, `string` is `System.String`, `bool` is `System.Boolean`. You'll see both forms in the wild; they're 100% interchangeable, and which one a codebase prefers is purely a style choice (the lowercase keyword form is overwhelmingly the convention).

---

[↑ Chapter Index](../) · [Next: Variables & Operators →](../02-variables-operators/)
