---
layout: default
title: "NuGet & Dependencies"
parent: "Project & Assembly Structure"
nav_order: 2
---

*NuGet package management and dependency resolution, compared with Gradle's dependency configurations*

## NuGet — .NET's Package Manager, Analogous to Maven/Gradle Dependencies

**NuGet** is the .NET ecosystem's package manager — the direct analogue of the Maven Central-backed dependencies Gradle resolves for a Kotlin/Android project. Packages are referenced in a `.csproj` (see [Solutions & Projects](../01-solutions-projects/)) by name and version, and resolved from the public **nuget.org** registry (or a private feed) at restore/build time — playing the same role `libs.retrofit`-style Gradle version-catalog entries play, just with a different package registry underneath.

*A NuGet reference — the direct parallel to a Gradle dependency line*

```xml
<ItemGroup>
  <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
</ItemGroup>
```

```kotlin
// The Gradle equivalent:
dependencies {
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
}
```

## Dependency Configurations — a Narrower Set Than Gradle's

Gradle offers a rich vocabulary of dependency configurations — `implementation`, `api`, `compileOnly`, `runtimeOnly`, `testImplementation` — each controlling exactly how far a dependency's visibility propagates through the module graph (a distinction the Kotlin guide's Gradle chapter covers in depth, since `implementation` vs `api` is precisely what keeps a module's internal dependencies from leaking into every downstream consumer's compile classpath). C#'s `.csproj` dependency model is meaningfully narrower here: there is no `.csproj`-level `implementation`/`api` distinction for `PackageReference`s at all — every `PackageReference` is, by default, transitively visible to any project that references yours, closer to Gradle's `api` behavior as the *only* option, not a deliberate choice you make per dependency.

| Gradle configuration | Visibility to downstream consumers | Closest C# equivalent |
| --- | --- | --- |
| `implementation` | Hidden from downstream consumers | No direct equivalent — NuGet references are transitively visible by default |
| `api` | Exposed to downstream consumers | The default (and only) behavior for `PackageReference` |
| `compileOnly` | Needed only to compile, not at runtime | `<PackageReference ... PrivateAssets="all" />`, a narrower, less commonly reached-for mechanism |
| `testImplementation` | Only visible to test code | A separate `PackageReference` inside a dedicated test project (C# tests conventionally live in their own project, not a source set within the same project) |

> **Key Insight:**
>
> This is a real API-surface-hygiene gap worth naming directly: Gradle's `implementation` vs `api` distinction exists specifically to prevent "dependency leakage" — a module depending on a JSON library `implementation`-style keeps that choice private, so swapping JSON libraries later doesn't ripple out and break every consumer's compile classpath. .NET's `PackageReference` model doesn't give you that lever out of the box; every NuGet dependency you add is, by default, visible transitively to anyone who references your project, which makes deliberately hiding an internal dependency choice a more manual, less idiomatic effort in C# than the one-word `implementation` keyword makes it in Gradle.

## Dependency Resolution and Version Conflicts — the Same Underlying Problem

Both ecosystems solve the same core problem — two dependencies transitively requiring different versions of a shared third dependency — the same way in spirit: NuGet resolves to (by default) the lowest version that satisfies all requirements unless told otherwise, similar in spirit to how Gradle's own conflict resolution picks a version across the dependency graph, and both let you pin an explicit version to override the automatic choice when the default resolution isn't what you want.

*Central version management — the closest .NET equivalent to a Gradle version catalog*

```xml
<!-- Directory.Packages.props, at the solution root -- centralizes versions
     across every project, the direct parallel to Gradle's libs.versions.toml -->
<Project>
  <ItemGroup>
    <PackageVersion Include="Newtonsoft.Json" Version="13.0.3" />
  </ItemGroup>
</Project>
```

```toml
# The Gradle version catalog this mirrors: libs.versions.toml
[versions]
retrofit = "2.11.0"
[libraries]
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
```

Central Package Management (via `Directory.Packages.props`) is a genuinely close, purpose-built parallel to Gradle's version catalog feature — both exist to solve the identical "every module/project pins the same dependency to the same version, declared exactly once" problem that otherwise causes version drift across a large multi-module/multi-project codebase.

## The Assets/Lock File — Reproducible Restores

`packages.lock.json` (opted into per-project) plays the same role as a Gradle `verification-metadata.xml`/lockfile — pinning the *exact* resolved dependency graph so a build is reproducible across machines and CI runs, rather than silently picking up a newer transitive version between builds.

---

← [Previous: Solutions & Projects](../01-solutions-projects/) · [↑ Chapter Index](../) · [Next: Unity Assembly Definitions →](../03-unity-assembly-definitions/)
