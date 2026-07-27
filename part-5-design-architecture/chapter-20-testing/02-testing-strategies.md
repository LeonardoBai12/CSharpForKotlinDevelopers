---
layout: default
title: "Testing Strategies"
parent: "Testing"
nav_order: 2
---

*Unit, integration, and play-mode tests in Unity, compared with Android's unit/integration/UI/E2E split*

## Mapping the Levels

| Android/Kotlin | Unity/C# | What changes |
| --- | --- | --- |
| Unit test (`test/`, JUnit) | EditMode test (NUnit, `[Test]`) | Same idea — isolate one class, no framework runtime needed |
| Integration test | Integration test — still typically EditMode, testing several plain C# classes together | Same idea — no engine-specific integration layer required if the classes under test don't touch `MonoBehaviour` |
| Instrumented/UI test (`androidTest/`, Espresso) | PlayMode test (`[UnityTest]`, coroutine-based) | Both require a real running environment — a device/emulator for Android, a running scene for Unity |
| End-to-end (Maestro, UI automation) | Manual Play-button testing, or engine-specific automation tooling | Unity's E2E automation ecosystem is less standardized than Android's — no single dominant tool plays Maestro's role |

## Unit Testing a Presenter — Applying MVP's Testability Payoff

[MVP, MVVM & Clean Architecture](../../chapter-19-design-patterns-architecture/04-mvp-mvvm-architecture/) argued that MVP's `IHealthView` abstraction makes `HealthPresenter` unit-testable with a fake view. Here's that payoff made concrete — an EditMode test requiring no Unity scene, no GameObject, no PlayMode at all.

*Testing a Presenter via a fake View — no scene, no PlayMode, pure NUnit*

```csharp
public class FakeHealthView : IHealthView
{
    public string LastText { get; private set; } = "";
    public float LastFill { get; private set; }
    public void SetHealthText(string text) => LastText = text;
    public void SetHealthBarFill(float value) => LastFill = value;
}

[TestFixture]
public class HealthPresenterTests
{
    [Test]
    public void TakeDamage_UpdatesViewWithCorrectValues()
    {
        // Arrange
        var view = new FakeHealthView();
        var presenter = new HealthPresenter(view, maxHealth: 100);

        // Act
        presenter.TakeDamage(30);

        // Assert
        Assert.AreEqual("70/100", view.LastText);
        Assert.AreEqual(0.7f, view.LastFill, 0.001f);
    }
}
```

```kotlin
// The Kotlin guide's own equivalent -- a ViewModel tested via a fake repository:
class GetUsersUseCaseTest {
    @Test
    fun `use case returns mapped users`() {
        val repository = FakeUserRepository()
        val useCase = GetUsersUseCase(repository)
        // ...
    }
}
```

This is the direct payoff of dependency inversion applied to testing, unchanged in principle from Kotlin: because `HealthPresenter` depends on the `IHealthView` **abstraction**, not the concrete `HealthView` `MonoBehaviour`, the test needs no scene, no GameObject, and no PlayMode — it's a plain, fast, EditMode NUnit test, exactly the "push logic behind an interface so it's fake-able" discipline the Kotlin guide's own testing chapter builds its entire strategy around.

## Integration Tests — Several Plain C# Classes Together

An integration test exercises several collaborating units together rather than one in isolation — a `Presenter` and a real (not faked) `HealthCalculator`, say, verifying the whole chain produces correct output. As in Android, these sit in the pyramid's middle tier: more realistic than a pure unit test, but slower and more fragile than one, so used more sparingly.

## PlayMode Tests — When You Genuinely Need the Engine Running

Reach for a PlayMode test specifically when the behaviour under test depends on something only the running engine provides: the `MonoBehaviour` lifecycle itself (does `OnEnable` actually fire when expected?), physics (`Rigidbody`/`Collider` interactions), coroutines resolving over real frames, or Unity's own scene-loading machinery from [Scenes, Navigation & Addressables](../../../part-4-unity-application/chapter-14-scenes-navigation/).

*A PlayMode test verifying actual MonoBehaviour lifecycle behaviour*

```csharp
[UnityTest]
public IEnumerator EnemySpawner_SpawnsCorrectNumberOfEnemies()
{
    var spawnerObject = new GameObject().AddComponent<EnemySpawner>();
    spawnerObject.SpawnWave(count: 5);

    yield return null;   // let a frame pass so Start()/Awake() on spawned enemies run

    var enemies = Object.FindObjectsByType<Enemy>(FindObjectsSortMode.None);
    Assert.AreEqual(5, enemies.Length);
}
```

## Why the Split Matters — the Same Pyramid Discipline

Exactly as the Kotlin guide argues that Clean Architecture naturally keeps most logic in the JVM-testable `test/` set, applying [Clean Architecture layering](../../chapter-19-design-patterns-architecture/04-mvp-mvvm-architecture/) in Unity — keeping domain logic as plain C# with no `UnityEngine` dependency — naturally keeps most of a Unity project's tests in the fast, EditMode tier. The projects that end up with slow, PlayMode-heavy test suites are usually the ones where game logic and engine/`MonoBehaviour` code were never separated in the first place — the identical architectural root cause the Kotlin guide identifies for Android projects with a bloated instrumented-test suite and a thin unit-test one.

> **Interview Tip:**
>
> If asked to justify why a Unity codebase should separate plain C# logic from `MonoBehaviour` code architecturally, testing speed is one of the most concrete, measurable arguments available: a domain class with no engine dependency runs its tests in milliseconds via EditMode; the same logic left tangled inside a `MonoBehaviour` typically forces every test for it into the slower PlayMode tier — the same "architecture drives testability" argument the Kotlin guide makes for Clean Architecture's domain layer, just made visible through a different (but analogous) pair of test-runner modes.

---

← [Previous: Testing Fundamentals](../01-testing-fundamentals/) · [↑ Chapter Index](../)
