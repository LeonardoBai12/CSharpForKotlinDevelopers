---
layout: default
title: "O — Open-Closed"
parent: "SOLID Principles"
nav_order: 2
---

*The open-closed principle, with a Unity/C# example*

## The Principle

The **open-closed principle (OCP)** states that classes should be open for extension but closed for modification — you should be able to add new behaviour without editing the internals of code that already works. This is identical in spirit to the Kotlin guide's framing, and the mechanism C# uses to achieve it — abstract classes and interfaces enabling polymorphism — is the same mechanism Kotlin uses, just with C#'s own keywords.

## A Violating Example — One Method Per Shape

*An AreaCalculator that must grow a new method for every new shape*

```csharp
public class AreaCalculator
{
    public float GetRectangleArea(Rectangle rectangle) => rectangle.Width * rectangle.Height;
    public float GetCircleArea(Circle circle) => circle.Radius * circle.Radius * Mathf.PI;
    // Adding a Pentagon means adding ANOTHER method here, and modifying this class again.
}

public class Rectangle { public float Width; public float Height; }
public class Circle { public float Radius; }
```

Every new shape requires editing `AreaCalculator` itself — the class is never "closed." Alternatively, collapsing this into one method with an `if`/`switch` per shape type doesn't fix the problem either; it just moves the "must edit this method for every new shape" pain into a single branching method instead of a growing pile of overloads.

## The Fix — an Abstract Base, One Virtual Method

*Shape as an abstract base — new shapes plug in without touching AreaCalculator*

```csharp
public abstract class Shape
{
    public abstract float CalculateArea();
}

public class Rectangle : Shape
{
    public float Width, Height;
    public override float CalculateArea() => Width * Height;
}

public class Circle : Shape
{
    public float Radius;
    public override float CalculateArea() => Radius * Radius * Mathf.PI;
}

public class AreaCalculator : MonoBehaviour
{
    public float GetArea(Shape shape) => shape.CalculateArea();   // never changes again
}
```

Adding a `Pentagon` later means writing one new class deriving from `Shape` — `AreaCalculator` itself is never touched again. If a new shape introduces a bug, you only need to examine that new shape's class; the old, already-working code is provably unaffected, because nothing about it changed.

> **Key Insight:**
>
> The e-book this example is drawn from applies the identical pattern to a more concrete gameplay case: an `AreaOfEffect` abstract base with `CalculateArea()`, and concrete `CircleEffect`/`HexagonalEffect`/`RectangleEffect`/`TriangularEffect` subclasses — an `EffectTrigger` component interacts with the base `AreaOfEffect` type without ever knowing which concrete effect it's touching. Adding a new area-of-effect shape to the game later requires zero changes to `EffectTrigger` — exactly the OCP payoff this section's simpler shape example demonstrates.

## Interfaces and Abstraction, Not Switch Statements

The practical guidance carries over unchanged from Kotlin: take advantage of interfaces and abstraction when designing classes that are likely to grow new variants, specifically to avoid unwieldy `switch`/`if` chains that must be revisited every time a new case appears. Once your classes are structured this way, adding new functionality over the life of a project becomes progressively easier rather than progressively riskier.

---

← [Previous: S — Single Responsibility](../01-srp/) · [↑ Chapter Index](../) · [Next: L — Liskov Substitution →](../03-lsp/)
