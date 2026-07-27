---
layout: default
title: "Quick Reference"
parent: "SOLID Principles"
nav_order: 6
---

*A one-page SOLID cheat sheet for C#/Unity*

| Principle | Question that triggers it | Solution | Unity/C# mechanism |
| --- | --- | --- | --- |
| SRP | Do multiple unrelated reasons force this class to change? | Split by responsibility | Multiple small `MonoBehaviour` components on one GameObject, coordinated by a thin owner |
| OCP | Am I editing old, working code to add a new variant? | Depend on an abstraction, add a new subclass instead | `abstract class` + `override`, avoiding growing `switch`/`if` chains |
| LSP | Does a subclass throw `NotImplementedException` or leave a base method blank? | Split the base into narrower capability interfaces | `interface` composition instead of one shared base class |
| ISP | Am I implementing methods I never actually use? | Split into focused, composable interfaces | Multiple small interfaces (`IMovable`, `IDamageable`) implemented à la carte |
| DIP | Does high-level code know a specific low-level implementation directly? | Insert an interface between them | `interface` (e.g. `ISwitchable`) sitting between a high-level and low-level class |

> **Interview Tip:**
>
> The same closing advice from Unity's own e-book applies as strongly as the Kotlin guide's own SOLID chapter closer: don't apply SOLID dogmatically. Filter every decision through the **KISS principle** ("keep it simple, stupid") — add the extra interface, abstract class, or split only when it earns its cost. A one-off `MonoBehaviour` with a single field needs no interface; SOLID exists to help you change code safely later, not to be followed as ritual on day one.

## What's Genuinely the Same vs Genuinely Different from Kotlin

| | Same as Kotlin | Different in C#/Unity |
| --- | --- | --- |
| SRP | Identical principle and reasoning | Expressed concretely via Unity's own Component model |
| OCP | Identical principle and reasoning | — |
| LSP | Identical principle and reasoning | C# has no `sealed`-hierarchy exhaustiveness check the way Kotlin's `sealed`+`when` does (see [OOP Foundations](../../../part-1-language-data-structures/chapter-02-oop-foundations/)) |
| ISP | Identical principle and reasoning | Interface-typed fields don't serialize in the Unity Inspector — a Unity-specific workaround is required |
| DIP | Identical principle and reasoning | C# draws a sharper practical line between abstract classes and interfaces than idiomatic Kotlin typically does |

SOLID's underlying value proposition — safer, more maintainable change over the life of a project — is entirely portable between the two languages. What differs is only the concrete syntax you reach for and a small number of platform-specific wrinkles (Inspector serialization, the missing exhaustiveness guarantee) worth knowing before they surprise you mid-project.

---

← [Previous: D — Dependency Inversion](../05-dip/) · [↑ Chapter Index](../)
