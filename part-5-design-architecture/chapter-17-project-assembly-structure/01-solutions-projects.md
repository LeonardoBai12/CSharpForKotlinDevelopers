---
layout: default
title: "Solutions & Projects"
parent: "Project & Assembly Structure"
nav_order: 1
---

*.sln and .csproj as the parallel to a Gradle multi-module project*

Before SOLID and design patterns can mean anything at scale, a project needs a physical structure those principles assume: separate, independently-compilable units with an explicit, enforced dependency graph between them. Gradle gives Kotlin/Android projects this through modules, each with its own `build.gradle.kts` and a colon-separated path (`:core:network`, `:feature:profile`). Plain .NET C# projects (outside Unity, covered separately in [Unity Assembly Definitions](../03-unity-assembly-definitions/)) reach the same destination through a different pair of file types: the **.csproj** and the **.sln**.

## .csproj — the Direct Parallel to a Module's build.gradle.kts

A **.csproj** file is the project file for a single compilable unit — the direct structural equivalent of one Gradle module's `build.gradle.kts`. It declares the project's target framework, its NuGet package references (covered in [NuGet & Dependencies](../02-nuget-dependencies/)), and its dependencies on other projects.

*A .csproj — the C# parallel to a module's build.gradle.kts*

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\Core.Domain\Core.Domain.csproj" />   <!-- like project(":core:domain") -->
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />    <!-- like a NuGet/Maven dependency -->
  </ItemGroup>
</Project>
```

```kotlin
// The Gradle module this most resembles:
// build.gradle.kts (:feature:profile)
dependencies {
    implementation(project(":core:domain"))
    implementation(libs.retrofit)
}
```

| Kotlin/Gradle | C#/.NET |
| --- | --- |
| A **module** | A **project** (one `.csproj`) |
| `build.gradle.kts` | `.csproj` |
| `implementation(project(":core:domain"))` | `<ProjectReference Include="...Core.Domain.csproj" />` |
| `implementation(libs.retrofit)` | `<PackageReference Include="..." />` |
| Colon-separated module path (`:core:network`) | No path concept — projects reference each other by relative file path |

## .sln — the Container With No Direct Gradle Equivalent

A **.sln** (solution) file is a level *above* the project — it's simply a list of `.csproj` files (and their build configurations) that belong together, opened as one workspace in an IDE. This is worth naming as a genuine structural difference: Gradle has no separate "solution" concept — a Gradle project's `settings.gradle.kts` (which lists included modules) plays a similar *listing* role, but Gradle module dependencies are declared **inside** each module's own build script, whereas a `.sln`'s primary job is closer to pure workspace bookkeeping — which projects to load together, not the dependency graph itself (that still lives in each `.csproj`'s own `ProjectReference` entries).

*A .sln — lists projects, doesn't itself declare dependencies*

```
Microsoft Visual Studio Solution File, Format Version 12.00
Project("{...}") = "Core.Domain", "Core.Domain\Core.Domain.csproj", "{GUID-1}"
EndProject
Project("{...}") = "Core.Data", "Core.Data\Core.Data.csproj", "{GUID-2}"
EndProject
Project("{...}") = "Feature.Profile", "Feature.Profile\Feature.Profile.csproj", "{GUID-3}"
EndProject
```

> **Key Insight:**
>
> The closest single-sentence mapping: a `.csproj` is a Gradle module; a `.sln` is roughly `settings.gradle.kts`'s "which modules exist" listing, but with no dependency-declaration role of its own — dependencies always live in the individual `.csproj` files, mirroring how Gradle dependencies always live in the individual module's own build script, never in `settings.gradle.kts`.

## Enforced Boundaries — the Same Compiler-Backed Guarantee

Exactly as the Kotlin guide's Gradle chapter emphasizes, a project boundary in C# is enforced by the compiler, not merely convention: project A can use types from project B only if A declares a `ProjectReference` to B, and only B's `public` types are visible across that boundary at all. If a `Core.Domain` project declares no reference to any UI framework, it is physically impossible for domain code to import a UI type — the solution simply won't compile, the identical guarantee the Kotlin guide describes for a Gradle `domain` module with no Android dependency.

## Modularization Strategies — the Same Two Choices, Translated

The same by-layer vs. by-feature choice the Kotlin guide's Gradle chapter lays out applies, project-for-project, in a .NET solution.

*By-feature project graph — the dominant strategy at scale, same shape as Gradle's*

```
App                                    // wires everything together
  -> Feature.Profile
  -> Feature.Checkout

Feature.Profile  -> Core.DesignSystem, Core.Data, Core.Domain
Feature.Checkout -> Core.DesignSystem, Core.Data, Core.Domain

Core.Data   -> Core.Domain, Core.Network
Core.Domain                            // the stable, dependency-free centre
```

| | Gradle (Kotlin/Android) | .NET (C#) |
| --- | --- | --- |
| Compilable unit | Module | Project (`.csproj`) |
| Declares dependencies | `build.gradle.kts` | `.csproj` (`ProjectReference`/`PackageReference`) |
| Workspace listing | `settings.gradle.kts` | `.sln` |
| By-feature naming | `:feature:profile` | `Feature.Profile` |
| By-layer naming | `:core:domain` | `Core.Domain` |

The trade-offs transfer without modification too: by-layer is simpler to set up but scales poorly as layer projects balloon and every team touches the same few projects; by-feature keeps each feature self-contained and independently ownable at the cost of more up-front project scaffolding — and, exactly as the Kotlin guide recommends, most large real-world .NET solutions land on the same hybrid: by-feature at the top level, by-layer structure inside each feature or inside the shared `Core.*` projects.

---

[↑ Chapter Index](../) · [Next: NuGet & Dependencies →](../02-nuget-dependencies/)
