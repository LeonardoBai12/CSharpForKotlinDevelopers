---
layout: default
title: "Core Engine Components"
parent: "Unity Lifecycle"
nav_order: 2
---

*GameObject, Component, Transform, and Scene as Unity's parallel to Android's core app components*

Android structures an app around a small set of core components — Activity, Fragment, Service, BroadcastReceiver — each with a defined role and a lifecycle the OS manages. Unity structures a game around a different, smaller set of building blocks — GameObject, Component, Transform, Scene — built around **composition** rather than Android's per-component inheritance hierarchies.

## GameObject — a Container, Not a Class You Extend

A **GameObject** is the fundamental entity in a Unity scene — but unlike an Android `Activity` or `Fragment`, which you *subclass* to add behaviour, a GameObject is a plain, non-specialized container that does nothing on its own. All actual behaviour and data come from **Components** attached to it. This is composition-over-inheritance made structural: instead of Android's "extend Activity, override lifecycle methods," Unity's model is "attach the Components that give this object the behaviour you want."

*A GameObject's identity comes entirely from what's attached to it*

```csharp
// There is no "PlayerGameObject : GameObject" subclassing in Unity.
// A GameObject named "Player" IS a Player because of what's attached to it:
//   Transform        (always present, every GameObject has exactly one)
//   SpriteRenderer    (how it's drawn)
//   Rigidbody2D       (how it's affected by physics)
//   PlayerController  (your own MonoBehaviour script, the actual gameplay logic)
```

> **Key Insight:**
>
> This is the deepest philosophical divergence in Part IV, worth sitting with: Android's core components are an **inheritance-based** model — you are-a `Activity`, you are-a `Fragment`. Unity's GameObject/Component model is a **composition-based** model — a GameObject *has-a* Transform, *has-a* Rigidbody, *has-a* your script. The [OOP Foundations](../../../part-1-language-data-structures/chapter-02-oop-foundations/) chapter's "favour composition over inheritance" guidance isn't just a style preference in Unity — it's the literal architecture the entire engine is built on.

## Component (MonoBehaviour) — Where Your Code Lives

A **Component** is a piece of data and/or behaviour attached to a GameObject. Your own game logic almost always takes the form of a class extending `MonoBehaviour` — Unity's base class that hooks into the lifecycle callbacks covered in [Lifecycle Fundamentals](../01-lifecycle-fundamentals/). Multiple components can (and typically do) coexist on one GameObject, each handling one concern — the practical, everyday expression of the Single Responsibility Principle covered in [Part V](../../../part-5-design-architecture/chapter-18-solid-principles/01-srp/).

*Multiple focused Components on one GameObject — SRP as engine architecture*

```csharp
public class Health : MonoBehaviour
{
    [SerializeField] private int _maxHp = 100;
    public int Current { get; private set; }
    void Awake() => Current = _maxHp;
    public void TakeDamage(int amount) => Current = Mathf.Max(0, Current - amount);
}

public class PlayerInput : MonoBehaviour
{
    void Update() { /* reads input, forwards it to other components */ }
}

// "Player" GameObject: Transform + Health + PlayerInput + SpriteRenderer + ...
// each concern is its own small, focused Component -- not one giant class
```

`GetComponent<T>()` is how one Component reaches another attached to the same (or a related) GameObject — the closest Unity gets to Android's dependency lookup, though notably with no compile-time guarantee the component actually exists (it returns `null` if not found, a runtime failure mode with no direct Kotlin/Android parallel since Android's equivalent lookups — `findViewById`, DI-provided dependencies — tend to fail earlier or more loudly).

## Transform — Every GameObject's Mandatory, Struct-Backed Position

Every GameObject has exactly one **Transform** component, always present, never removable — it holds the object's position, rotation, and scale, and defines its place in the scene's hierarchy (parent/child relationships, the closest Unity concept to a Fragment's containing Activity, though used pervasively for spatial nesting rather than screen composition). This is also the sharpest possible real-world application of the [struct vs class](../../../part-1-language-data-structures/chapter-04-memory-hashing/) distinction from Part I: `Transform.position` and `.rotation` are backed by `Vector3`/`Quaternion` **structs**, which is exactly why `transform.position.x = 5` famously does not compile the way you'd expect, and why `transform.position = new Vector3(5, transform.position.y, transform.position.z)` (or reading into a local, mutating, writing back) is the correct idiom.

*Transform — the concrete, everyday payoff of understanding value types*

```csharp
// Won't compile: Vector3 is a struct: transform.position returns a COPY
// transform.position.x = 5;

// Correct: read the struct out, mutate the copy, write the whole struct back
Vector3 pos = transform.position;
pos.x = 5;
transform.position = pos;
```

## Scene — the Closest Parallel to an Activity/Screen, With a Real Twist

A **Scene** is a container for a set of GameObjects — conceptually the closest match to an Android `Activity` or top-level screen, and covered in depth (loading, additive scenes, Addressables) in [Scenes, Navigation & Addressables](../../chapter-14-scenes-navigation/). The genuine twist with no Android equivalent: Unity scenes can be loaded **additively**, meaning multiple scenes can be active simultaneously, layered on top of one another (a UI overlay scene loaded alongside a gameplay scene, for instance) — Android's model, by contrast, keeps exactly one Activity in the foreground at a time (with Fragments providing sub-screen composition within it), with no equivalent notion of several independent top-level "screens" being simultaneously live and rendering together.

### The four building blocks at a glance

| Unity concept | Role | Closest Android/Kotlin parallel |
| --- | --- | --- |
| GameObject | An entity in the scene; a container with no inherent behaviour | Loosely, a View — but composition-only, no subclassing |
| Component / MonoBehaviour | Attached behaviour/data; your actual code | Activity/Fragment (but via composition, not inheritance) |
| Transform | Mandatory position/rotation/scale + hierarchy | Nothing direct — View layout position is the loosest analogue |
| Scene | A container of GameObjects; loadable/unloadable | Activity/top-level screen — but multiple can be active at once |

---

[↑ Chapter Index](../)
