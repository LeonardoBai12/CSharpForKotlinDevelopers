---
layout: default
title: "Unity Assembly Definitions"
parent: "Project & Assembly Structure"
nav_order: 3
---

*Assembly Definition files (.asmdef) as Unity's mechanism for modular compilation — the closest parallel to Gradle modules*

Unity projects don't use `.csproj`/`.sln` as their primary source of truth the way plain .NET projects do — Unity generates those files automatically for IDE purposes, but the *real* modularization mechanism inside a Unity project is a Unity-specific asset type: the **Assembly Definition** file (`.asmdef`). This is the piece of the compilation-structure story that's genuinely Unity-specific, and the closest thing Unity has to Gradle's module graph.

## The Default (No .asmdef): One Giant Assembly

Without any Assembly Definition files, **every script in a Unity project's `Assets` folder compiles into one single, monolithic assembly** — the direct opposite of Gradle's default multi-module posture, and the single biggest reason Unity projects without `.asmdef` files suffer from painfully slow iteration: change *any* script, anywhere in the project, and Unity must recompile the entire codebase before you can press Play.

> **Key Insight:**
>
> This inverts the default you're used to from Kotlin/Android: a fresh Android project already gets Gradle's incremental, per-module recompilation for free the moment you add a second module. A fresh Unity project gets the *opposite* default — one giant assembly — until you deliberately introduce Assembly Definitions to split it up. Adopting `.asmdef` files is not an optional performance tweak for any Unity project past a trivial size; it's the direct equivalent of the Kotlin guide's "modularize for faster incremental builds" chapter, just requiring an explicit opt-in Unity doesn't nudge you toward by default.

## Creating an Assembly Definition — Drawing a Module Boundary

Placing an `.asmdef` file in a folder tells Unity "everything under here compiles as its own separate assembly" — the direct action-level equivalent of adding a new module to a Gradle project.

*An .asmdef file — Unity's module boundary, the parallel to build.gradle.kts*

```json
{
    "name": "Game.Gameplay",
    "references": [
        "Game.Core",
        "Game.Data"
    ],
    "includePlatforms": [],
    "excludePlatforms": []
}
```

| Gradle module concept | Unity Assembly Definition concept |
| --- | --- |
| `build.gradle.kts` | `.asmdef` (JSON-based, not a script) |
| `implementation(project(":core:domain"))` | `"references": ["Game.Core"]` |
| Module name (`:feature:profile`) | `"name": "Game.Gameplay"` |
| Whole project compiles as many modules by default | Whole project compiles as **one** assembly by default, until you add `.asmdef` files |

## Why This Matters — the Same Four Wins, Unity-Flavored

The exact same four modularization benefits the Kotlin guide's Gradle chapter lists apply here, largely unchanged in substance:

1. **Faster incremental compiles** — editing a script inside one `.asmdef`-bounded assembly only recompiles that assembly and whatever depends on it, not the entire `Assets` folder. On a large Unity project this is the difference between a multi-minute domain reload every time you save a script and a near-instant one.
2. **Enforced separation of concerns** — exactly as a Kotlin `domain` module with no Android dependency makes importing an Activity a compile error, a `Game.Core` assembly with no reference to `Game.UI` makes it a compile error for core gameplay logic to reach into UI code.
3. **Parallel work across teams** — separate assemblies give separate teams clear, enforced ownership boundaries, the same as separate Gradle feature modules.
4. **Reusability** — a shared, well-bounded assembly (utility code, a design system) can be reused across multiple Unity projects by simply copying or packaging the folder, the same reuse story as a shared Gradle `core` module.

## Editor-Only Assemblies — a Genuinely Unity-Specific Wrinkle

Unity Assembly Definitions have one capability with no direct Gradle parallel: an `.asmdef` can be marked to include **only the Editor platform**, meaning code inside it is completely stripped from any actual game build and exists purely for Unity Editor tooling (custom inspectors, editor windows, build scripts). This is a real, first-class distinction Gradle doesn't need to make the same way, since Android has no equivalent "runs only inside Android Studio, never ships" compilation target.

*An Editor-only assembly — code that never ships in a build*

```json
{
    "name": "Game.Editor",
    "references": ["Game.Core"],
    "includePlatforms": ["Editor"]
}
```

## Assembly Definition References vs Package Assemblies

Just as a Gradle module can depend on an external Maven artifact *or* another local module, a Unity `.asmdef` can reference another local `.asmdef` *or* a package's own assembly (from the Unity Package Manager, Unity's closest analogue to a NuGet/Maven registry, covered conceptually alongside NuGet in [NuGet & Dependencies](../02-nuget-dependencies/) — though the Unity Package Manager governs Unity-specific packages and assets, not general-purpose .NET libraries).

| Concern | Gradle (Kotlin/Android) | Unity (C#) |
| --- | --- | --- |
| Default modularity | Off by default, module per Gradle project | Off by default, one assembly for the whole project |
| Module/assembly boundary file | `build.gradle.kts` | `.asmdef` (JSON) |
| External package manager | Gradle + Maven/NuGet | Unity Package Manager (+ NuGet for pure .NET libraries) |
| Tooling-only code | No equivalent distinction | Editor-only `.asmdef` (`includePlatforms: ["Editor"]`) |

> **Interview Tip:**
>
> If asked why a large Unity project feels slow to iterate on, "no Assembly Definitions" is one of the first things to check — it's the single most common, most impactful structural fix, directly analogous to discovering an Android project has everything crammed into one Gradle module and would benefit enormously from splitting it by feature.

---

← [Previous: NuGet & Dependencies](../02-nuget-dependencies/) · [↑ Chapter Index](../)
