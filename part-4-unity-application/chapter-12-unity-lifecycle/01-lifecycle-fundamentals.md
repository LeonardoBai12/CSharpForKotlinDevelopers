---
layout: default
title: "Lifecycle Fundamentals"
parent: "Unity Lifecycle"
nav_order: 1
---

*The MonoBehaviour lifecycle — Awake, OnEnable, Start, Update, FixedUpdate, LateUpdate, OnDisable, OnDestroy — mapped against the Activity/Fragment lifecycle*

Every Android engineer internalizes the Activity/Fragment lifecycle as a sequence of callbacks the OS invokes at specific moments — `onCreate`, `onStart`, `onResume`, and so on. Unity's `MonoBehaviour` has a directly analogous concept: a fixed sequence of "magic method" callbacks the engine invokes automatically on every script attached to an active `GameObject`, without you ever calling them yourself. The *shape* of the idea — a component-lifecycle contract the platform drives, not you — transfers exactly; the specific callback names and the reason for each one's existence is genuinely new.

## The Core Callback Sequence

*A MonoBehaviour showing every core lifecycle callback, in the order Unity calls them*

```csharp
public class Enemy : MonoBehaviour
{
    void Awake()      { /* called once, when the object is instantiated */ }
    void OnEnable()   { /* called every time the object/component becomes enabled */ }
    void Start()      { /* called once, before the first frame update */ }
    void FixedUpdate(){ /* called on a fixed timestep, for physics */ }
    void Update()     { /* called once per frame */ }
    void LateUpdate() { /* called once per frame, after all Update calls finish */ }
    void OnDisable()  { /* called when the object/component becomes disabled */ }
    void OnDestroy()  { /* called once, when the object is about to be destroyed */ }
}
```

| Unity callback | Called | Closest Android/Kotlin parallel |
| --- | --- | --- |
| `Awake()` | Once, immediately on instantiation, before any `Start()` | `onCreate()` — one-time setup |
| `OnEnable()` | Every time the GameObject/component becomes active | `onStart()` — becomes visible/active (can repeat) |
| `Start()` | Once, right before the first frame it's active for | A one-time-only variant of `onStart()` — no Android equivalent runs *only once* the way `Start()` does |
| `Update()` | Every frame | No Android equivalent — Android has no "run this every rendered frame" lifecycle callback by default |
| `FixedUpdate()` | On a fixed timestep, independent of frame rate | No Android equivalent at all |
| `LateUpdate()` | Every frame, after all `Update()` calls finish | No Android equivalent |
| `OnDisable()` | Every time the GameObject/component becomes inactive | `onStop()` — becomes invisible/inactive (can repeat) |
| `OnDestroy()` | Once, when the object is about to be destroyed | `onDestroy()` — final teardown |

> **Key Insight:**
>
> The single biggest structural difference to internalize: Android's lifecycle is driven by **system/user events** (the user navigates away, rotates the device, the OS reclaims memory) — it has no notion of "once per rendered frame." Unity's lifecycle is driven by the **render loop itself** — `Update()`/`LateUpdate()` exist specifically because a game engine's fundamental unit of time is the frame, a concept Android's component lifecycle has no reason to expose at all. This is the clearest single illustration of why "Unity replaces Android" as this guide's application layer: the two platforms are solving genuinely different problems (a windowed OS app vs. a continuously-rendering simulation).

## Awake vs Start vs OnEnable — Three "Setup" Callbacks Where Android Has One

This is the detail that trips up newcomers the most, because Android's `onCreate()` maps to *three* different Unity callbacks depending on what you actually need:

- **`Awake()`** runs once, as early as possible, **regardless of whether the component is enabled**. Use it for internal setup that doesn't depend on any other object already being initialized — caching a reference to another component on the *same* GameObject (`GetComponent<T>()`), for instance.
- **`OnEnable()`** runs every time the GameObject/component transitions to active — including repeatedly, if you disable and re-enable it. This is the closest thing Unity has to "becomes visible again," and it's exactly where you'd subscribe to an event you must symmetrically unsubscribe from in `OnDisable()`.
- **`Start()`** runs once, after every active object's `Awake()` has already run, but before the first `Update()`. Use it for setup that *does* depend on other objects already being initialized — reading a value from a different GameObject that needed its own `Awake()` to run first.

*Awake for same-object setup, Start for cross-object setup — no Android equivalent for this specific split*

```csharp
public class PlayerController : MonoBehaviour
{
    private Rigidbody _rb;
    private GameManager _gameManager;

    void Awake()
    {
        _rb = GetComponent<Rigidbody>();   // safe: this GameObject's own component
    }

    void Start()
    {
        // Safe here, NOT guaranteed safe in Awake(): every other object's
        // Awake() has already run by the time Start() fires.
        _gameManager = FindFirstObjectByType<GameManager>();
    }
}
```

> **Interview Tip:**
>
> If asked "why does Unity have both `Awake()` and `Start()` when Android gets by with one `onCreate()`," the precise answer is ordering guarantees across *multiple independent objects* in the same scene. Unity guarantees every active object's `Awake()` has run before *any* object's `Start()` runs — giving you a safe window (`Start()`) to reach across to another object that needed its own one-time setup first. Android's single-Activity, single-`onCreate()` model doesn't have this "many independently-initializing siblings" problem in the same way a scene full of GameObjects does.

## Update vs FixedUpdate vs LateUpdate — the Frame-Driven Trio, No Android Equivalent

- **`Update()`** runs once per rendered frame — input polling, most gameplay logic, anything that should track visually smooth motion.
- **`FixedUpdate()`** runs on a fixed timestep (configurable, defaulting to 50 times per second), **independent of the actual frame rate** — physics calculations belong here specifically because physics needs a consistent, predictable time step to stay stable and deterministic, regardless of whether the game is currently rendering at 30fps or 144fps.
- **`LateUpdate()`** runs once per frame, guaranteed to run only after every object's `Update()` has already run this frame — the standard place for camera-following logic, since you want the camera to react *after* every character has already moved for the frame, not before.

> **Warning:**
>
> A very common beginner mistake with no real Android/Kotlin equivalent bug shape: moving a `Rigidbody` (a physics-driven object) inside `Update()` instead of `FixedUpdate()`. Because `Update()`'s timing is tied to the variable frame rate while the physics engine's internal state advances on `FixedUpdate()`'s fixed timestep, moving a Rigidbody from `Update()` produces jittery, frame-rate-dependent motion — the fix is always to do physics-affecting work in `FixedUpdate()`, and purely visual/input work in `Update()`.

## OnDisable / OnDestroy — Cleanup, With a Genuine C#-Language Overlay

`OnDisable()` and `OnDestroy()` play the same conceptual "release what you acquired" role as Android's `onStop()`/`onDestroy()` — this is exactly where you'd unsubscribe from a C# `event` you subscribed to in `OnEnable()` (see [Async Streams](../../../part-3-async-csharp/chapter-10-async-await/04-async-streams/) for why C# leans on `event` where Kotlin leans on `SharedFlow`), avoiding precisely the kind of leaked-subscription bug the [Garbage Collection](../../../part-1-language-data-structures/chapter-05-garbage-collection/) chapter's static-event example warned about.

*Symmetric OnEnable/OnDisable — the Unity-specific home for subscribe/unsubscribe discipline*

```csharp
public class ScoreListener : MonoBehaviour
{
    void OnEnable()  => GameEvents.ScoreChanged += HandleScoreChanged;
    void OnDisable() => GameEvents.ScoreChanged -= HandleScoreChanged;   // symmetric, mandatory

    private void HandleScoreChanged(int score) { /* ... */ }
}
```

---

[↑ Chapter Index](../) · [Next: Core Engine Components →](../02-core-components/)
