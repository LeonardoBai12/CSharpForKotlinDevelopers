---
layout: default
title: "The C#/Unity Compilation Pipeline"
parent: "Part IV — Unity Application Layer"
nav_order: 1
has_children: true
---

*How C# source becomes CIL, then either Mono JIT-compiles it or IL2CPP ahead-of-time compiles it to native code — the parallel to Android's source → bytecode → DEX → ART pipeline*

This is the start of the guide's most heavily-adapted part. Where Kotlin's Android chapters had a specific platform (Android/ART) to map every concept onto, C#'s most common non-web deployment target is a game engine — Unity — with its own compilation model, lifecycle, and constraints that have no Android equivalent at all. This chapter opens Part IV with the compilation pipeline, because everything downstream (performance characteristics, what's safe to reflect over, how big your build is) traces back to which of Unity's two scripting backends compiled your code.

## From C# to CIL — Unchanged from Part I

As covered in [C# Foundations](../../../part-1-language-data-structures/chapter-01-csharp-foundations/01-language-basics/), C# source always compiles first to **CIL** (Common Intermediate Language), regardless of where it will ultimately run — this stage is identical whether you're building an ASP.NET Core API or a Unity game. Unity's own C# compiler produces the same CIL any other .NET/C# compiler would. What's genuinely Unity-specific is what happens to that CIL *next*, and here Unity offers a choice Android's ART pipeline doesn't: two different **scripting backends**.

## Mono — the JIT Backend

**Mono** is an independent, open-source implementation of the .NET runtime that predates Unity's adoption of it, and it's the backend closest in spirit to how the JVM/ART runs Kotlin bytecode: it JIT-compiles CIL to native machine code **as the game runs**, the same "compile the hot paths just before you need them" strategy ART itself uses. Mono is fast to build (no C++ intermediate step) and is available on most desktop targets and some mobile configurations, but it pays a real cost in startup time and peak runtime performance compared to the alternative below — a gap that widens as a project's codebase grows.

## IL2CPP — the AOT Backend, No Android Equivalent

**IL2CPP** ("Intermediate Language To C++") is where Unity's pipeline genuinely diverges from anything in the Android/Kotlin world: it takes your CIL and **transpiles it to C++ source code**, which a native platform compiler (Clang, MSVC, or similar) then compiles ahead-of-time into a real native binary — no bytecode shipped, no JIT step at runtime at all.

*The two pipelines, side by side*

```
Mono:    C# source → CIL (assembly) → JIT-compiled to native code, AT RUNTIME
IL2CPP:  C# source → CIL (assembly) → transpiled to C++ → compiled to native code, AT BUILD TIME
```

| | Mono | IL2CPP |
| --- | --- | --- |
| Compilation strategy | JIT — native code generated at runtime | AOT — native code generated at build time |
| Build time | Fast | Slower (extra C++ transpile + native compile step) |
| Startup time / runtime performance | Slower, especially as the codebase grows | Faster — the gap widens with project size |
| Where it's the *only* option | — | iOS, consoles, WebGL — anywhere the platform forbids runtime code generation entirely |
| Reverse-engineering difficulty | Lower — ships readable-ish IL | Higher — ships compiled native code, no IL to decompile |
| Closest Android/Kotlin equivalent | ART's JIT tier | **None** — ART's AOT/JIT hybrid doesn't transpile through an intermediate systems language |

> **Key Insight:**
>
> This is worth stating precisely, since it's the biggest structural divergence in this whole guide's Part IV: Android's ART already does something conceptually similar to IL2CPP's motivation (ahead-of-time compiling bytecode for better runtime performance), but it does so *directly* from DEX bytecode to native machine code — it never routes through an intermediate C++ representation the way IL2CPP does. IL2CPP's "compile to a systems language, then compile that" pipeline has no real parallel anywhere in the Kotlin/Android compilation story.

## Why This Choice Matters Beyond Performance

IL2CPP isn't purely a performance decision — it's mandatory on several platforms (iOS, most consoles, WebGL) specifically because those platforms forbid runtime code generation entirely, meaning Mono's JIT approach simply cannot run there at all. It's also meaningfully harder to reverse-engineer, since a compiled native binary is a much higher bar to decompile back to readable logic than IL bytecode is — a point picked up again in [Unity Security & Engine Internals](../../chapter-15-security-internals/01-security-fundamentals/).

> **Interview Tip:**
>
> If asked "why would you ever choose Mono over IL2CPP if IL2CPP is faster and more secure," the honest answer is iteration speed during development — Mono's fast build times make the edit-build-test loop noticeably quicker, which is why many teams develop against Mono (where available) and only switch to IL2CPP for release/platform-mandated builds. This is a genuinely different trade-off shape than anything in Android development, where you don't typically choose your bytecode-to-native strategy per build configuration the way Unity project settings let you choose a scripting backend per platform.

## Reflection — a Real IL2CPP-Specific Constraint

Because IL2CPP ships compiled native code rather than IL, and because its build process performs aggressive **stripping** of unused code to keep binary size down, heavy use of C# reflection (`Type.GetType`, dynamically invoking members by name, some serialization libraries) can silently fail in an IL2CPP build even though it worked fine under Mono in the editor — a class of "works in the editor, breaks in a device build" bug with no direct Android/Kotlin parallel (Android's R8/ProGuard, covered in the Kotlin guide's compilation chapter, has an analogous stripping/obfuscation step, but Kotlin reflection failures from it are far less commonly hit in everyday app code than they are in Unity IL2CPP builds). The practical mitigation — link/preserve configuration files telling the stripper which types and members must survive — is conceptually the same idea as ProGuard/R8 keep rules, just Unity-specific in its exact syntax.

---

[↑ Chapter Index](../)
