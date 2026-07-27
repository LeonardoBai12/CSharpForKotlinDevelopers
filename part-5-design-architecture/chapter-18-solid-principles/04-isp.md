---
layout: default
title: "I — Interface Segregation"
parent: "SOLID Principles"
nav_order: 4
---

*The interface segregation principle, with a Unity/C# example*

## The Principle

The **interface segregation principle (ISP)** states that no client should be forced to depend on methods it doesn't use. It's SRP's idea applied specifically to interfaces: keep them small and focused, rather than one large interface bundling every method any implementer might conceivably need.

## A Violating Example — One Interface for Every Kind of Unit

*A bloated IUnitStats interface covering movement, combat, and RPG stats all at once*

```csharp
public interface IUnitStats
{
    float Health { get; set; }
    int Defense { get; set; }
    void Die();
    void TakeDamage();
    void RestoreHealth();

    float MoveSpeed { get; set; }
    void GoForward();
    void TurnLeft();
    void TurnRight();

    int Strength { get; set; }
    int Dexterity { get; set; }
    int Endurance { get; set; }
}
```

Now imagine adding a destructible crate: it needs `Health`/`TakeDamage`/`Die` but has no business implementing `MoveSpeed`, `GoForward`, `Strength`, or `Dexterity` — it doesn't move and has no RPG stats. Forced to implement `IUnitStats` anyway, the crate class ends up with a pile of meaningless stub methods it's compelled to define but never genuinely uses.

## The Fix — Split Into Focused, Composable Interfaces

*Splitting one bloated interface into several narrow ones*

```csharp
public interface IMovable
{
    float MoveSpeed { get; set; }
    void GoForward();
    void TurnLeft();
    void TurnRight();
}

public interface IDamageable
{
    float Health { get; set; }
    void Die();
    void TakeDamage();
    void RestoreHealth();
}

public interface IUnitStats
{
    int Strength { get; set; }
    int Dexterity { get; set; }
    int Endurance { get; set; }
}

public interface IExplodable
{
    float ExplosiveForce { get; set; }
    void Explode();
}
```

Because a C# class can implement any number of interfaces, each concrete type mixes in only what it genuinely needs:

*Composing exactly the capabilities each concrete type actually needs*

```csharp
public class ExplodingBarrel : MonoBehaviour, IDamageable, IExplodable { /* ... */ }
public class EnemyUnit : MonoBehaviour, IDamageable, IMovable, IUnitStats { /* ... */ }
```

`ExplodingBarrel` never has to fake a `MoveSpeed` it doesn't have; `EnemyUnit` picks up everything relevant to a mobile, statted combatant. Neither class carries dead, meaningless methods forced on it by an oversized shared interface.

> **Key Insight:**
>
> ISP and LSP reinforce each other in practice: the previous section's `Train`/`ITurnable` fix and this section's `ExplodingBarrel`/`IUnitStats` fix are the same underlying move — split a monolithic contract into focused capabilities, then compose only what a concrete type honestly supports, rather than forcing every implementer through one bloated interface (or one bloated base class) that assumes everyone needs everything.

## A Unity-Specific Wrinkle: Interfaces Don't Serialize in the Inspector

Worth flagging as a genuinely Unity-specific gotcha with no C#-language-level parallel: even a `[SerializeField]` or `public` field typed as an interface **will not appear in the Unity Inspector** — Unity's serialization system only understands concrete types (classes deriving from `MonoBehaviour` or `ScriptableObject`), because interfaces are abstract by nature and hold no data of their own to serialize.

*Working around interface serialization — serialize the concrete type, cast at runtime*

```csharp
public interface IInteractable
{
    void Interact();
}

public class DoorController : MonoBehaviour, IInteractable
{
    public void Interact() => Debug.Log("Door opened");
}

public class GameManager : MonoBehaviour
{
    [SerializeField] private MonoBehaviour interactableObject;   // serialize the CONCRETE type

    void Start()
    {
        if (interactableObject is IInteractable interactable)    // cast at runtime with 'is'
        {
            interactable.Interact();
        }
    }
}
```

The workaround — serialize a reference to the concrete `MonoBehaviour`, then use the `is` pattern (from [Language Features](../../../part-1-language-data-structures/chapter-03-idiomatic-csharp/03-language-features/)) to check and cast to the interface at runtime — is standard Unity practice, and worth knowing before you spend time debugging why an interface-typed `[SerializeField]` field stubbornly refuses to show up in the Inspector.

---

← [Previous: L — Liskov Substitution](../03-lsp/) · [↑ Chapter Index](../) · [Next: D — Dependency Inversion →](../05-dip/)
