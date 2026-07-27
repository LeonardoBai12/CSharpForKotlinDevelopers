---
layout: default
title: "D — Dependency Inversion"
parent: "SOLID Principles"
nav_order: 5
---

*The dependency inversion principle, with a Unity/C# example, plus interfaces vs abstract classes in C#*

## The Principle

The **dependency inversion principle (DIP)** states that high-level modules should not depend directly on low-level modules — both should depend on abstractions. This is the identical idea the Kotlin guide develops at length in [OOP Foundations](../../../part-1-language-data-structures/chapter-02-oop-foundations/) (the `OrderService`/`OrderRepository` example) and returns to via Robert C. Martin's Clean Architecture framing: any dependency can be inverted by inserting an interface between a caller and a concrete class, letting the source-code dependency point in the opposite direction from the runtime control flow.

## A Violating Example — a Switch Hardwired to a Door

*Switch depends directly on the concrete Door class*

```csharp
public class Switch : MonoBehaviour
{
    public Door Door;
    private bool _isActivated;

    public void Toggle()
    {
        _isActivated = !_isActivated;
        if (_isActivated) Door.Open(); else Door.Close();
    }
}

public class Door : MonoBehaviour
{
    public void Open() => Debug.Log("The door is open.");
    public void Close() => Debug.Log("The door is closed.");
}
```

This works, but `Switch` (the high-level module — "something happens when triggered") is hardwired directly to `Door` (the low-level module — one specific mechanism). Wanting the same switch to also activate a light, or a trap, or a giant robot, means either adding more methods to `Switch` (violating [OCP](../02-ocp/)) or writing an entirely separate switch class per device — neither of which scales.

## The Fix — an Interface Between High-Level and Low-Level Code

*ISwitchable inverts the dependency — Switch no longer knows about Door specifically*

```csharp
public interface ISwitchable
{
    bool IsActive { get; }
    void Activate();
    void Deactivate();
}

public class Switch : MonoBehaviour
{
    public ISwitchable Client;

    public void Toggle()
    {
        if (Client.IsActive) Client.Deactivate(); else Client.Activate();
    }
}

public class Door : MonoBehaviour, ISwitchable
{
    private bool _isActive;
    public bool IsActive => _isActive;
    public void Activate()   { _isActive = true;  Debug.Log("The door is open."); }
    public void Deactivate() { _isActive = false; Debug.Log("The door is closed."); }
}
```

Now `Switch` depends only on the `ISwitchable` abstraction — it works with a `Door`, a `Light`, a `Trap`, or anything else that implements `ISwitchable`, with zero changes to `Switch` itself. This is dependency inversion made concrete: the high-level policy ("toggle whatever's wired to me") and the low-level detail ("this is specifically a door") both depend on the shared `ISwitchable` contract, rather than the high-level code depending directly on the low-level implementation.

> **Key Insight:**
>
> Loose coupling and high cohesion are the two objectives DIP is actually chasing, in service of each other: each dependency between classes is a point of risk (a change to one can break the other), so the fewer, more abstract the dependencies, the more each class can change independently. This is the identical Clean Architecture reasoning the Kotlin guide develops via Robert C. Martin's *"Any source-code dependency, regardless of where it is, can be inverted"* — DIP is that same insight, applied at the scale of two individual classes rather than whole architectural layers.

## Interfaces vs Abstract Classes — a Genuine C# Decision Point

Both interfaces and abstract classes achieve abstraction in C#, and — unlike Kotlin, where the two are more interchangeable in everyday use — C# draws a sharper practical line between them worth knowing explicitly, since choosing between them is a real, recurring decision in idiomatic C# design.

| | Abstract class | Interface |
| --- | --- | --- |
| Method implementation | Can fully or partially implement methods | Can declare default method bodies (a newer capability — see [OOP Foundations](../../../part-1-language-data-structures/chapter-02-oop-foundations/)), but is still primarily a pure contract |
| Fields/variables | Can declare and use fields | Cannot declare fields (only methods and properties) |
| Static members | Can have them | Cannot |
| Constructors | Can have them | Cannot |
| Access modifiers | Can use `protected`, `private`, etc. | All members are implicitly `public` |
| Multiple inheritance | A class can inherit from **only one** abstract class | A class can implement **any number** of interfaces |

The practical guidance from Unity's own e-book: use an **abstract class** when you want to share real, common implementation (fields, constructors, protected helper logic) across a family of related concrete classes — the same "is-a" relationship that already needs to hold for [LSP](../03-lsp/) to be satisfied. Reach for an **interface** when you need flexibility to mix in a capability across otherwise-unrelated classes (a "has-a"/"can-do" relationship) — exactly the [ISP](../04-isp/)-style composition this whole chapter has been building toward. The two aren't mutually exclusive: a class can derive from one abstract class *and* implement several interfaces simultaneously — an NPC robot, for instance, might inherit its core behaviour from an abstract `Robot` base class while separately implementing `ISwitchable` to gain the ability to be turned on and off.

---

← [Previous: I — Interface Segregation](../04-isp/) · [↑ Chapter Index](../) · [Next: Quick Reference →](../06-quick-reference/)
