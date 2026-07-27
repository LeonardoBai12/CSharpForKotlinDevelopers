---
layout: default
title: "S — Single Responsibility"
parent: "SOLID Principles"
nav_order: 1
---

*The single-responsibility principle, with a Unity/C# example drawn from the "Level up your code" e-book*

SOLID transfers to C# and Unity essentially unchanged as a set of ideas — these are language-agnostic principles about how to structure object-oriented code, and this chapter mirrors the Kotlin guide's SOLID chapter section-for-section, drawing its Unity C# examples largely from Unity's own "Level up your code with design patterns and SOLID" e-book (2024), the same source flagged in this guide's introduction and referenced throughout [Part IV](../../../part-4-unity-application/).

## The Principle

The **single-responsibility principle (SRP)** states that a class should have one reason to change — it does one thing and encapsulates only the logic for that one thing. Exactly as the Kotlin guide frames it: prefer many small, focused classes over one monolithic class. Nothing about this principle is Kotlin- or C#-specific; it's a statement about class design that applies identically in both languages.

## SRP as Unity's Own Architecture

Unity's own [GameObject/Component model](../../../part-4-unity-application/chapter-12-unity-lifecycle/02-core-components/) is, as covered in Part IV, SRP made structural: a GameObject typically holds a `Transform`, a `Renderer`, a `Rigidbody`, and your own script — each component doing exactly one thing, composed together rather than crammed into one class. If you've used Unity at all, you've already been living inside a system built around this principle before ever learning its name.

## A Violating Example — Too Many Responsibilities in One MonoBehaviour

*A Player MonoBehaviour with three unrelated responsibilities crammed together*

```csharp
public class UnrefactoredPlayer : MonoBehaviour
{
    [SerializeField] private string inputAxisName;
    [SerializeField] private float positionMultiplier;
    private float _yPosition;
    private AudioSource _bounceSfx;

    void Start() => _bounceSfx = GetComponent<AudioSource>();

    void Update()
    {
        float delta = Input.GetAxis(inputAxisName) * Time.deltaTime;
        _yPosition = Mathf.Clamp(_yPosition + delta, -1, 1);
        transform.position = new Vector3(transform.position.x, _yPosition * positionMultiplier, transform.position.z);
    }

    void OnTriggerEnter(Collider other) => _bounceSfx.Play();
}
```

This one class handles input reading, movement, *and* audio playback — three unrelated reasons to change bundled into one script. It's small today, but every new responsibility added to it (scoring, animation triggers, health) makes it harder to understand, test, and hand off to a teammate who only needs to touch one of those concerns.

## The Fix — Split by Responsibility

*The same behaviour, split into single-purpose components*

```csharp
[RequireComponent(typeof(PlayerAudio), typeof(PlayerInput), typeof(PlayerMovement))]
public class Player : MonoBehaviour
{
    [SerializeField] private PlayerAudio _playerAudio;
    [SerializeField] private PlayerInput _playerInput;
    [SerializeField] private PlayerMovement _playerMovement;

    void Start()
    {
        _playerAudio = GetComponent<PlayerAudio>();
        _playerInput = GetComponent<PlayerInput>();
        _playerMovement = GetComponent<PlayerMovement>();
    }
}

public class PlayerAudio : MonoBehaviour { /* only sound effects */ }
public class PlayerInput : MonoBehaviour { /* only reads and translates input */ }
public class PlayerMovement : MonoBehaviour { /* only moves the player */ }
```

`Player` now coordinates, but each concern — audio, input, movement — lives in its own focused component, exactly the same SRP payoff the Kotlin guide describes for splitting a bloated ViewModel or use-case class: each piece can be understood, modified, and reused independently.

> **Key Insight:**
>
> Unity's own e-book adds a specific, practical guardrail here worth carrying over verbatim: don't oversimplify to the extreme by creating classes with just one method each. SRP is about cohesive responsibility, not minimum line count — a common rule of thumb some teams use is a soft ceiling around 200–300 lines per class as a signal to reconsider, not a hard rule to chase for its own sake.

## Why It Matters — Readability, Extensibility, Reusability

The same three payoffs apply whether you're writing Kotlin or C#: **readability** (short, focused classes are easier to read and reason about), **extensibility** (small classes are safer to subclass or modify without unintended side effects), and **reusability** (a narrowly-scoped `PlayerAudio` component can be reused on any GameObject that needs sound effects, independent of whatever else that GameObject does).

---

[↑ Chapter Index](../) · [Next: O — Open-Closed →](../02-ocp/)
