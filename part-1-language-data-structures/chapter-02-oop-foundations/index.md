---
layout: default
title: "OOP Foundations"
parent: "Part I — C# Language & Data Structures"
nav_order: 2
has_children: true
---

*The four pillars of Object-Oriented Programming, expressed in C#*

Object-Oriented Programming is the paradigm underpinning both Kotlin/Android and C#/Unity — the four pillars you already know don't change when you cross languages, only their concrete syntax does. This chapter walks the same four pillars as the Kotlin guide, in the same order, so you can lean on what you already understand and focus purely on the C# mechanism that expresses each one.

## 1. Encapsulation

Encapsulation bundles data and the behaviour that operates on it inside a single unit — the class — while restricting direct external access to internal state. C# expresses this through the same idea of visibility modifiers, with one extra option Kotlin doesn't have. There are five: **public** (visible everywhere), **private** (visible only within the declaring type — C#'s default for class members, unlike Kotlin where **public** is the default), **protected** (visible to the class and its subclasses), **internal** (visible within the same assembly — the parallel to Kotlin's module-scoped **internal**), and **protected internal** (protected OR internal — accessible to subclasses *or* anything in the same assembly, a union C# has that Kotlin doesn't).

| Kotlin | C# | Visible to |
| --- | --- | --- |
| `public` (default) | `public` | Everywhere |
| (no direct match) | `private` (default for class members) | Only the declaring type |
| `protected` | `protected` | The class and its subclasses |
| `internal` | `internal` | The same module / assembly |
| — (no equivalent) | `protected internal` | Subclasses OR same assembly (union) |
| — (no equivalent) | `private protected` | Subclasses, but only within the same assembly (intersection) |

> **Interview Tip:**
>
> The default-visibility swap is the detail that bites people crossing languages both ways: in Kotlin, a class member with no modifier is `public`; in C#, a class member with no modifier is `private`. Forgetting this in C# means you write a method intending it to be callable from outside and it silently isn't — the compiler will tell you the moment another file tries to call it, but it's a very common first surprise.

*Encapsulation — hidden state with controlled mutation*

```csharp
public class BankAccount
{
    // Internal state is private: nobody can assign to it directly
    private double _balance;

    public BankAccount(double initialBalance)
    {
        _balance = initialBalance;
    }

    // Public methods enforce the rules (invariants) of the class
    public void Deposit(double amount)
    {
        if (amount <= 0) throw new ArgumentException("Deposit must be positive");
        _balance += amount;
    }

    public bool Withdraw(double amount)
    {
        if (amount <= 0 || amount > _balance) return false;
        _balance -= amount;
        return true;
    }

    // Read-only access -- callers can observe but not mutate
    public double CurrentBalance => _balance;
}

var account = new BankAccount(100.0);
account.Deposit(50.0);           // OK -- goes through the rule check
// account._balance = -9999.0;   // COMPILE ERROR -- _balance is private
Console.WriteLine(account.CurrentBalance);   // 150.0
```

### The backing field pattern — properties replace Kotlin's backing property idiom

Where Kotlin pairs a private mutable backing property with a public read-only exposure (`private val _state` / `val state: StateFlow<T> = _state.asStateFlow()`), C# has a *language-level* feature that does the same job more directly: the **property**, with independently-controlled `get`/`set` accessibility. A property with a `private set` behaves exactly like Kotlin's backing-property pattern, but without needing two separate declarations.

*A C# property with a private setter — the built-in equivalent of Kotlin's backing property*

```csharp
public class UserViewModel
{
    // Public read, but only this class can assign it -- no separate backing field needed
    public UiState State { get; private set; } = UiState.Loading;

    public void Refresh()
    {
        State = UiState.Loading;   // only the ViewModel can mutate
    }
}
```

```kotlin
// The Kotlin idiom this replaces, from the Kotlin guide, for comparison:
class UserViewModel : ViewModel() {
    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state: StateFlow<UiState> = _state.asStateFlow()

    fun refresh() {
        _state.value = UiState.Loading
    }
}
```

This is one of the clearest structural differences you'll meet early: Kotlin properties are convention (a `val`/`var` plus optional custom accessors you write yourself); **C# properties are a first-class language construct**, with `get`/`set` (or `init`, covered below) as dedicated syntax, and the compiler synthesizes the backing field for you when you don't need custom logic. We return to properties in depth — computed properties, `init`-only setters, cached backing fields — in [Idiomatic C#](../chapter-03-idiomatic-csharp/01-class-types/).

## 2. Inheritance

Inheritance lets a subclass acquire a superclass's behaviour, establishing an *IS-A* relationship. Here C# makes the **opposite** default choice from Kotlin, and it's worth knowing cold: **C# classes and methods are open (inheritable/overridable) by default.** To prevent subclassing you must explicitly mark a class `sealed`; to prevent overriding a specific method in a derived class you mark it in the base as `virtual` — and only `virtual` (or `abstract`) methods can be overridden at all, using the `override` keyword at the call site.

| | Kotlin | C# |
| --- | --- | --- |
| Default for a class | `final` (cannot be subclassed) | Open (can be subclassed) |
| Enable subclassing | `open class` | (default — no keyword needed) |
| Prevent subclassing | (default) | `sealed class` |
| Default for a method | `final` (cannot be overridden) | Non-virtual (cannot be overridden) |
| Enable overriding | `open fun` | `virtual` (in the base), `override` (in the subclass) |

*Inheritance — virtual/override vs Kotlin's open/override*

```csharp
public class Animal
{
    public string Name { get; }
    public Animal(string name) => Name = name;

    // virtual -> subclasses are allowed to override this
    public virtual string Sound() => "...";

    // non-virtual by default -> every Animal breathes the same way
    public void Breathe() => Console.WriteLine($"{Name} is breathing");
}

public class Dog : Animal
{
    public Dog(string name) : base(name) { }
    public override string Sound() => "Woof";
}

public class Cat : Animal
{
    public Cat(string name) : base(name) { }
    public override string Sound() => "Meow";
}

List<Animal> animals = [new Dog("Rex"), new Cat("Mia")];
foreach (var animal in animals)
{
    animal.Breathe();                                  // inherited unchanged
    Console.WriteLine($"{animal.Name}: {animal.Sound()}");  // overridden per type
}
```

> **Key Insight:**
>
> C#'s open-by-default and Kotlin's final-by-default reflect a real, and often-debated, philosophical difference between the ecosystems. Kotlin's designers made classes final by default specifically to nudge developers toward composition over inheritance — every subclassable type is an explicit, deliberate choice. C# inherited its open-by-default stance from Java/C++ tradition. The practical upshot for you: in C#, **reach for `sealed` deliberately** on classes not designed for extension (the same way you'd simply *not* write `open` in Kotlin) — it isn't automatic, so it's a habit you'll need to build going the other direction.

Favour composition over inheritance for the same reasons in both languages — the fragile base class problem doesn't care which language you're writing. C# has no direct language keyword equivalent to Kotlin's `by` for class delegation; you implement the interface and manually forward each call to an injected instance, or reach for a source generator / third-party library that synthesizes the forwarding for you.

*Composition without a `by` keyword — manual forwarding*

```csharp
public interface ILogger { void Log(string msg); }

public class ConsoleLogger : ILogger
{
    public void Log(string msg) => Console.WriteLine($"[LOG] {msg}");
}

// No 'by' keyword in C# -- forwarding is written by hand
public class UserRepository : ILogger
{
    private readonly ILogger _logger;
    public UserRepository(ILogger logger) => _logger = logger;

    public void Log(string msg) => _logger.Log(msg);   // manual forward

    public void Save(User user) => Log($"Saving {user.Id}");
}
```

## 3. Polymorphism

Polymorphism — many forms through one supertype — works identically in concept: code written against an `interface` or base class keeps working when you add a new implementation. C# has both subtype polymorphism (interfaces, abstract/virtual methods) and parametric polymorphism (generics), exactly like Kotlin.

*Subtype polymorphism — one contract, many shapes*

```csharp
public interface IShape
{
    double Area();
    double Perimeter();
}

public class Circle(double radius) : IShape
{
    public double Area() => Math.PI * radius * radius;
    public double Perimeter() => 2 * Math.PI * radius;
}

public class Rectangle(double w, double h) : IShape
{
    public double Area() => w * h;
    public double Perimeter() => 2 * (w + h);
}

// This method never changes, even when you add a new IShape later.
void Describe(IShape shape) =>
    Console.WriteLine($"area={shape.Area():F2} perimeter={shape.Perimeter():F2}");

List<IShape> shapes = [new Circle(5.0), new Rectangle(4.0, 6.0)];
shapes.ForEach(Describe);
```

The one place this diverges from Kotlin is exhaustiveness. Kotlin's `sealed class`/`sealed interface` gives the compiler a *closed*, fully-known set of subtypes, so a `when` over it needs no `else` and the compiler flags every `when` that doesn't handle a newly-added case. C# has no direct equivalent language construct — there's no `sealed interface` that restricts implementations to a known set the way Kotlin's does (C#'s `sealed` on a class only blocks *further subclassing*, it doesn't create a closed hierarchy the compiler can exhaustively check). The closest C# gets is a `switch` expression over a type hierarchy or, more precisely, over a Kotlin-`sealed`-like set of `record` subtypes — but the compiler's exhaustiveness warning there is heuristic, not a hard guarantee the way Kotlin's is.

*The closest C# approximation of exhaustive sealed-class modelling*

```csharp
public abstract record UiState
{
    public sealed record Loading : UiState;
    public sealed record Success(List<User> Data) : UiState;
    public sealed record Error(string Message) : UiState;
}

string Render(UiState state) => state switch
{
    UiState.Loading => "spinner",
    UiState.Success s => $"list of {s.Data.Count}",
    UiState.Error e => $"error: {e.Message}",
    _ => throw new ArgumentOutOfRangeException(nameof(state)),
    // ^ C# still wants a discard arm for full safety -- the compiler's
    //   exhaustiveness check here is a warning, not the hard guarantee
    //   Kotlin's sealed-class `when` gives you.
};
```

> **Key Insight:**
>
> This is a genuine capability gap worth remembering when you reach for it out of habit: Kotlin's `sealed` + exhaustive `when` is a *compiler-enforced* closed-world guarantee — add a new subtype, and every non-exhaustive `when` in your codebase fails to compile until you handle it. C# gets you most of the ergonomics (nested `record` hierarchies, rich pattern matching) but not that hard guarantee; disciplined C# codebases keep the discard arm with a `throw` specifically to convert the missing case into a runtime failure fast, since the compiler won't always catch it for you at build time.

## 4. Abstraction

Abstraction hides implementation behind a simple, essential contract — interfaces and abstract classes work exactly as you'd expect from Kotlin, with C#'s own `interface`/`abstract class` keywords.

*Abstraction — interface as a contract the caller depends on*

```csharp
public interface IUserRepository
{
    Task<User?> FindByIdAsync(string id);
    Task SaveAsync(User user);
    Task DeleteAsync(string id);
}

// The ViewModel depends ONLY on the abstraction.
public class UserViewModel(IUserRepository repo)
{
    public async Task LoadAsync(string id)
    {
        var user = await repo.FindByIdAsync(id);
        State = user is not null
            ? new UiState.Success([user])
            : new UiState.Error("Not found");
    }

    public UiState State { get; private set; } = UiState.Loading;
}
```

Because the ViewModel depends on the abstraction, exactly as in Kotlin, you can swap a real network repository for an in-memory fake in unit tests without touching a line of ViewModel code — the same practical payoff, the same route into the Dependency Inversion Principle covered in [Part V](../../../part-5-design-architecture/chapter-18-solid-principles/05-dip/).

### Interfaces vs abstract classes: one C#-specific wrinkle

Historically, the deciding line between "reach for an interface" and "reach for an abstract class" was identical in both languages: interfaces for a pure contract with no state, abstract classes when you need to share state or a partially-implemented method. C#'s interfaces have since grown **default interface methods** (an interface method with a body, used when it's absent from the implementer) — narrowing, but not eliminating, that gap. Kotlin interfaces have supported default method bodies for longer, so this is one of the few places C# was actually playing catch-up to a Kotlin capability rather than the reverse.

### The four pillars at a glance

| Pillar | Hides / Provides | Kotlin Mechanism | C# Mechanism |
| --- | --- | --- | --- |
| Encapsulation | Hides internal data | `private`/`internal`, backing property | `private`/`internal`, property with `private set` |
| Inheritance | Reuses behaviour | `open class`/`override`/`by` | `virtual`/`override`, manual forwarding (no `by`) |
| Polymorphism | Provides many forms | `interface`/`sealed class`/generics | `interface`/`record` hierarchies/generics (no true closed hierarchies) |
| Abstraction | Hides implementation | `interface`/`abstract class` | `interface` (with default methods)/`abstract class` |

---

[↑ Chapter Index](../)
