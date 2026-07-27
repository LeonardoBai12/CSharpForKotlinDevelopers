---
layout: default
title: "L — Liskov Substitution"
parent: "SOLID Principles"
nav_order: 3
---

*The Liskov substitution principle, with a Unity/C# example*

## The Principle

The **Liskov substitution principle (LSP)** states that a subclass must be substitutable for its base class — anywhere code expects the base type, a derived instance must work correctly, with no surprises. This is exactly the Kotlin guide's framing, and the classic warning sign is identical in both languages: a derived class throwing a "not implemented" exception, or leaving a base method's behaviour blank, is a dead giveaway that LSP has been violated, even with no compiler error in sight.

## A Violating Example — Vehicles That Don't All Behave Like Vehicles

*A Vehicle base class that assumes every vehicle can turn*

```csharp
public class Vehicle
{
    public float Speed = 100;
    public virtual void GoForward() { /* ... */ }
    public virtual void Reverse() { /* ... */ }
    public virtual void TurnLeft() { /* ... */ }
    public virtual void TurnRight() { /* ... */ }
}

public class Car : Vehicle { /* all four methods make sense */ }

public class Train : Vehicle
{
    // A train can't leave its tracks -- TurnLeft/TurnRight have no valid implementation.
    public override void TurnLeft() => throw new NotImplementedException();
    public override void TurnRight() => throw new NotImplementedException();
}
```

*A Navigator expecting every Vehicle to support all four base operations*

```csharp
public class Navigator
{
    public void Move(Vehicle vehicle)
    {
        vehicle.GoForward();
        vehicle.TurnLeft();     // crashes if 'vehicle' happens to be a Train
        vehicle.GoForward();
    }
}
```

`Train` is a subtype of `Vehicle` in name only — passing one into `Navigator.Move` throws at runtime, because `Train` cannot honestly fulfil the contract `Vehicle` promises. This is an LSP violation even though the code compiles cleanly; the C# compiler has no way to catch "this override doesn't actually behave like the base class," only a human reviewing the design can.

## The Fix — Split Capabilities Into Interfaces, Favor Composition Over Inheritance

*Splitting the single Vehicle base into capability-specific interfaces*

```csharp
public interface IMovable
{
    void GoForward();
    void Reverse();
}

public interface ITurnable
{
    void TurnLeft();
    void TurnRight();
}

public class RoadVehicle : IMovable, ITurnable { /* cars, trucks -- can do all four */ }
public class RailVehicle : IMovable            { /* trains -- only moves forward/back */ }

public class Car : RoadVehicle { }
public class Train : RailVehicle { }   // no longer forced to fake a TurnLeft/TurnRight
```

`Car` and `Train` no longer share a single base class that overpromises what every subtype can do — `Train` simply never claims to implement `ITurnable` in the first place, so there's no method to fake or leave broken. This is the same "favour composition over inheritance" guidance from [OOP Foundations](../../../part-1-language-data-structures/chapter-02-oop-foundations/), applied specifically to fixing an LSP violation: instead of forcing a shared base class to cover every possible capability, express each capability as its own interface and mix in only the ones that genuinely apply.

> **Key Insight:**
>
> Software engineering calls this general trap the **circle-ellipse problem**: real-world "is-a" intuition (a train "is a" vehicle, a circle "is a" special case of an ellipse) doesn't always translate cleanly into a safe inheritance hierarchy. Let your software design — specifically, "does the subtype genuinely support every operation the base type promises?" — drive your class hierarchy, not your prior real-world assumptions about what should logically inherit from what.

## Guardrails for Staying LSP-Compliant

- **A `NotImplementedException` (or a blank overridden method) is a dead giveaway** you've violated LSP — even with no explicit error thrown, if a subclass doesn't genuinely behave like its base type, the principle is broken.
- **Keep the base class's abstraction minimal** — the more logic and assumed capability you pile into a base class, the more likely some future subtype won't actually fit it.
- **Check the class's public API before establishing a hierarchy** — real-world categorization ("both are vehicles") doesn't automatically mean a safe shared base class exists.

---

← [Previous: O — Open-Closed](../02-ocp/) · [↑ Chapter Index](../) · [Next: I — Interface Segregation →](../04-isp/)
