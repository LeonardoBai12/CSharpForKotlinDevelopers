---
layout: default
title: "Scenes, Navigation & Addressables"
parent: "Part IV — Unity Application Layer"
nav_order: 4
has_children: true
---

*Scene loading, additive scenes, and the Addressables system, as the parallel to deep links and NavController-driven navigation*

Android's navigation story is about moving between and composing screens within a single running app process — deep links routing external intents to a destination, `NavController` managing a back stack of composable destinations. Unity's navigation story operates one level up: it's about which **Scenes** (introduced in [Core Engine Components](../../chapter-12-unity-lifecycle/02-core-components/)) are currently loaded and active in memory, and, increasingly, about **which assets even ship inside which loadable chunk** in the first place.

## Scene Loading — Single vs Additive

`SceneManager.LoadScene` is the baseline API, with two loading modes that map onto two different Android navigation shapes.

*Single mode — the parallel to a full-screen Activity transition*

```csharp
// Replaces the current scene entirely -- everything in the old scene is unloaded
SceneManager.LoadScene("GameplayScene", LoadSceneMode.Single);
```

*Additive mode — no direct Android equivalent*

```csharp
// Loads ALONGSIDE the current scene -- both are now active simultaneously
SceneManager.LoadScene("PauseMenuOverlay", LoadSceneMode.Additive);
```

`LoadSceneMode.Single` is the closer Android parallel — one destination replaces another, old state is torn down, much like navigating to a new full-screen `Activity` or the top-level destination in a `NavController`. `LoadSceneMode.Additive`, as flagged in the previous chapter, has no real Android equivalent: it lets a pause-menu scene, a HUD scene, and a gameplay scene all be simultaneously loaded and rendering together, each independently loadable and unloadable — a genuinely different model from Android's "exactly one foreground Activity" rule.

*Async scene loading — the idiomatic default, not blocking*

```csharp
public async Task LoadGameplaySceneAsync()
{
    var operation = SceneManager.LoadSceneAsync("GameplayScene");
    while (!operation.isDone)
    {
        UpdateLoadingBar(operation.progress);   // 0.0 to ~0.9 while loading, then completes
        await Task.Yield();
    }
}
```

Loading asynchronously — via `SceneManager.LoadSceneAsync`, `await`-ed exactly as covered in [Part III](../../../part-3-async-csharp/chapter-10-async-await/) — is the idiomatic default for anything beyond trivial scenes, for the same reason async I/O is idiomatic on Android: a large scene load can take real time, and blocking the main thread for it freezes the frame entirely.

## Addressables — Asset Management With No Direct Android Equivalent

**Addressables** is Unity's system for referencing and loading assets (prefabs, scenes, textures, and more) by a string "address" or key, rather than by a hard, baked-in project reference — and it's the piece of this chapter with the least direct Android parallel, because it solves a problem specific to how game builds are packaged: letting you decide, independently of code, which assets ship in the base build versus which are fetched on demand (from local disk or a remote CDN) at runtime.

*Loading an Addressable scene — async by design, using the same Task-based model as the rest of C#*

```csharp
public async Task LoadLevelAsync(string address)
{
    var handle = Addressables.LoadSceneAsync(address, LoadSceneMode.Additive);
    var sceneInstance = await handle.Task;
    // sceneInstance.ActivateAsync() if you deferred activation for a loading-screen handoff
}
```

Addressables' `LoadSceneAsync` returns a handle whose completion you can `await` directly — plugging cleanly into the `Task`-based async model from [Part III](../../../part-3-async-csharp/chapter-10-async-await/) rather than requiring a separate coroutine-based API, which is a genuinely convenient point of consistency with the rest of modern C#.

> **Key Insight:**
>
> The closest conceptual (not mechanical) Android parallel to Addressables is **dynamic feature modules** and **on-demand resource delivery** via Play Feature Delivery — both let an app defer downloading part of its content until it's actually needed, rather than shipping everything in the initial install. But Addressables goes further as an everyday *content-referencing* system, not just an install-size optimization: even assets that always ship in the base build are commonly referenced through Addressables purely for the loose-coupling and swap-ability it gives (referencing a prefab by address, rather than a hard scene reference, means the asset behind that address can change without touching any code that loads it) — a day-to-day architectural habit with no real Android equivalent, since Android's resource system (`R.drawable.icon`, etc.) is inherently a hard, compile-time reference.

## Navigation as an Architectural Concern

Beyond raw scene-loading mechanics, most non-trivial Unity projects still benefit from the same discipline the Kotlin guide's deep-links chapter argues for on Android: a **single, centralized navigation/scene-flow coordinator** rather than scattering `SceneManager.LoadScene` calls throughout gameplay code — the Unity-side parallel to routing all Android navigation decisions through a `NavController` rather than letting arbitrary Fragments call `startActivity` directly.

| Concern | Android | Unity |
| --- | --- | --- |
| Full-screen transition | `NavController` navigate / new Activity | `SceneManager.LoadScene(Single)` |
| Layered/overlay UI | Fragment overlays within one Activity | `SceneManager.LoadScene(Additive)` — multiple full scenes, not just fragments |
| Deferred/on-demand content | Play Feature Delivery, dynamic modules | Addressables — a pervasive, everyday content-reference system, not just an install-size tool |
| Centralizing navigation logic | Route through `NavController`, not ad hoc `startActivity` | Route through a single scene-flow coordinator, not ad hoc `SceneManager` calls |

---

[↑ Chapter Index](../)
