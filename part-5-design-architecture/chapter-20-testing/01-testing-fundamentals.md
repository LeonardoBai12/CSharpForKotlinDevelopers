---
layout: default
title: "Testing Fundamentals"
parent: "Testing"
nav_order: 1
---

*The testing pyramid and FIRST principles in .NET/Unity, with NUnit and the Unity Test Framework*

The testing pyramid and the FIRST principles are, like SOLID, language-agnostic ideas — this section carries them over from the Kotlin guide essentially unchanged in substance, translated to C#'s testing tools. What's genuinely Unity-specific is the physical split between test kinds, which — as in the Kotlin guide's own Android split between `test/` and `androidTest/` — maps directly onto which of your code depends on the engine and which doesn't.

## The Testing Pyramid — Unchanged

| Level | What it tests | Speed / cost | Proportion |
| --- | --- | --- | --- |
| Unit | One class/method in isolation | Milliseconds, no engine needed | Most (the base) |
| Integration | Several units working together | Slower, may touch real systems | Some (the middle) |
| End-to-end (Play) | Whole flows as a player, in a running scene | Slowest, most fragile | Few (the tip) |

The reasoning is identical to the Kotlin guide's: fast, stable unit tests should form the broad base, catching most logic errors in milliseconds; slow, fragile end-to-end tests should be reserved for the handful of critical flows worth their cost. An inverted pyramid — mostly slow Play Mode tests — produces the same maintenance pain in Unity that mostly-instrumented-test Android suites produce.

## The Unity Split: EditMode vs PlayMode — the Direct Parallel to test/ vs androidTest/

The **Unity Test Framework (UTF)** integrates directly with **NUnit** — the same mature .NET testing library used broadly across non-Unity C# projects — and splits tests into two modes whose distinction maps closely onto the Kotlin guide's JVM-only-`test/`-vs-instrumented-`androidTest/` split.

| | EditMode tests | PlayMode tests |
| --- | --- | --- |
| Runs where | Editor only, on `EditorApplication.update`, no Play needed | As a coroutine, requires entering Play mode (in-Editor or on a device/build) |
| Analogous to | Android's `test/` (JVM-only) | Android's `androidTest/` (instrumented) |
| Can run coroutines? | No | Yes, via the `[UnityTest]` attribute |
| Speed | Fast — no scene, no Play mode | Slower — spins up a running scene |
| Best for | Plain C# logic: domain code, calculations, non-engine classes | Engine-dependent behaviour: MonoBehaviour lifecycle, physics, coroutines |

*A NUnit EditMode test — the direct parallel to a Kotlin JUnit test/ case*

```csharp
using NUnit.Framework;

public class DamageCalculatorTests
{
    [Test]
    public void TakeDamage_ReducesHealth_ByExactAmount()
    {
        // Arrange
        var health = new Health(maxHealth: 100);

        // Act
        health.TakeDamage(30);

        // Assert
        Assert.AreEqual(70, health.Current);
    }
}
```

```kotlin
// The Kotlin/JUnit equivalent this mirrors, from the Kotlin guide's own testing chapter:
class GetUsersUseCaseTest {
    @Test
    fun `use case returns mapped users`() { /* given / when / then */ }
}
```

*A PlayMode test using [UnityTest] — needed only when the test must yield/wait across frames*

```csharp
using System.Collections;
using NUnit.Framework;
using UnityEngine.TestTools;

public class PlayerJumpTests
{
    [UnityTest]
    public IEnumerator Player_ReturnsToGround_AfterJumping()
    {
        var player = new GameObject().AddComponent<PlayerController>();
        player.Jump();

        yield return new WaitForSeconds(1f);   // requires PlayMode -- can't run in EditMode

        Assert.IsTrue(player.IsGrounded);
    }
}
```

> **Key Insight:**
>
> The rule for choosing which mode a test belongs in is the direct Unity-flavored restatement of the Kotlin guide's own "keep logic in the JVM-testable set" advice: use the plain NUnit `[Test]` attribute (EditMode) unless the test genuinely needs to wait a frame, tick a coroutine, or observe engine behaviour that only exists while actually running — in which case, and only then, reach for `[UnityTest]` and PlayMode. Exactly as Clean Architecture's domain layer (covered in [MVP, MVVM & Clean Architecture](../../chapter-19-design-patterns-architecture/04-mvp-mvvm-architecture/)) keeps business logic free of `UnityEngine` references specifically so it stays fast, EditMode-testable C#, rather than requiring a slower PlayMode run.

## FIRST — Unchanged From the Kotlin Guide

The FIRST acronym (Fast, Independent, Repeatable, Self-validating, Timely) from *The Pragmatic Programmer*/*Clean Code* transfers without a single word of modification — it's a statement about what makes any test trustworthy, in any language.

| Letter | Principle | The Unity-specific violation to watch for |
| --- | --- | --- |
| F | Fast | A test that unnecessarily requires PlayMode when EditMode would suffice |
| I | Independent | Tests sharing static/singleton state (see [Singleton pattern](../../chapter-19-design-patterns-architecture/01-creational-patterns/)) between runs |
| R | Repeatable | A test that depends on real device sensors, real network calls, or frame-timing flakiness |
| S | Self-validating | A test that logs to the Console for a human to eyeball, rather than asserting |
| T | Timely | Written alongside the code, not bolted on after a bug is found |

> **Interview Tip:**
>
> The most common Unity-specific FIRST violation, worth calling out by name: tests that reach into a live scene's GameObjects or singletons rather than constructing plain, isolated instances — this breaks **Independent**, since test order or leftover state from a previous test can silently affect the next one. Prefer constructing the object under test directly (`new Health(100)`, as above) over relying on a scene hierarchy whenever the logic being tested doesn't actually require one.

---

[↑ Chapter Index](../) · [Next: Testing Strategies →](../02-testing-strategies/)
