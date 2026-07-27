---
layout: default
title: "Behavioral Patterns"
parent: "Design Patterns & Architecture"
nav_order: 2
---

*Command, State, Observer, and Strategy, with Unity C# examples*

## Command Pattern

The **command pattern** encapsulates a method call — an action — as an object, rather than invoking it directly. Storing these command objects in a collection (a stack or queue) lets you control *when* they run, replay them, or undo them — the mechanism behind undo/redo systems and input-history-driven gameplay (a fighting game's combo detection, a strategy game's plan-then-execute turn structure).

*ICommand + a CommandInvoker — undoable player movement*

```csharp
public interface ICommand
{
    void Execute();
    void Undo();
}

public class CommandInvoker
{
    private static readonly Stack<ICommand> _undoStack = new();

    public static void ExecuteCommand(ICommand command)
    {
        command.Execute();
        _undoStack.Push(command);
    }

    public static void UndoCommand()
    {
        if (_undoStack.Count > 0) _undoStack.Pop().Undo();
    }
}

public class MoveCommand : ICommand
{
    private readonly PlayerMover _player;
    private readonly Vector3 _movement;

    public MoveCommand(PlayerMover player, Vector3 movement)
    {
        _player = player;
        _movement = movement;
    }

    public void Execute() => _player.Move(_movement);
    public void Undo() => _player.Move(-_movement);   // reverse the movement vector
}
```

The caller (an input handler, say) never calls `PlayerMover.Move` directly — it wraps the intended action in a `MoveCommand` and hands it to `CommandInvoker.ExecuteCommand`, which both runs it and remembers it for a later `UndoCommand` call. Adding a redo stack is a small extension: push undone commands onto a second stack, and clear that stack whenever a genuinely new action occurs.

**Trade-off:** command objects add real structure (a class per action) — worthwhile once undo/redo, replay, or input buffering is a real requirement, overkill for one-off, never-undone actions.

## State Pattern

The **state pattern** solves a problem the Gang of Four frame precisely: an object's behaviour should change when its internal state changes, and each state's behaviour should be defined independently, so adding a new state doesn't touch existing ones. The naive alternative — one big `switch` over an enum inside `Update()` — technically tracks state but fails that second half: every new state means editing the same growing switch statement, violating [OCP](../../chapter-18-solid-principles/02-ocp/).

*IState + a StateMachine — each state is its own class*

```csharp
public interface IState
{
    void Enter();
    void Execute();   // runs every frame while this state is active
    void Exit();
}

public class StateMachine
{
    public IState CurrentState { get; private set; }

    public void Initialize(IState startingState)
    {
        CurrentState = startingState;
        startingState.Enter();
    }

    public void TransitionTo(IState nextState)
    {
        CurrentState.Exit();
        CurrentState = nextState;
        nextState.Enter();
    }

    public void Execute() => CurrentState?.Execute();
}

public class IdleState : IState
{
    private readonly PlayerController _player;
    public IdleState(PlayerController player) => _player = player;

    public void Enter() { /* play idle animation */ }
    public void Execute() { /* check input -- transition to WalkState if moving */ }
    public void Exit() { }
}
```

Each state (`IdleState`, `WalkState`, `JumpState`) owns its own entry/per-frame/exit logic and decides its own transition conditions — adding a new state is a new class, with zero changes to any existing state. Unity's own **Animator** window is, structurally, this same pattern already built into the engine: each animation clip is a state, exactly one is active at a time, and transitions carry conditions — worth recognizing the parallel when you see it.

**Improvement paths:** pair state transitions with the observer pattern below (fire an event on entering/exiting a state so other systems can react); introduce a hierarchy (a shared `GroundedState` base that `WalkState`/`RunState` both extend) once several states start sharing common logic.

## Observer Pattern

The **observer pattern** lets one object (the **subject**) broadcast changes to any number of interested objects (the **observers**) without the subject needing to know who they are or what they'll do — a "one-to-many," loosely-coupled notification mechanism, the same radio-tower analogy the Kotlin guide uses for its own event/Flow-based observer discussions.

C# gives you this pattern as a **language-level feature** — the `event` keyword, introduced already in [Async Streams](../../../part-3-async-csharp/chapter-10-async-await/04-async-streams/) as the parallel to Kotlin's `SharedFlow` — rather than something you build entirely from scratch the way you might in a language with no built-in publish/subscribe syntax.

*A plain C# event as the observer pattern — subject broadcasts, observers subscribe*

```csharp
public class Health : MonoBehaviour
{
    public event Action<int> OnDamaged;   // the subject's broadcast channel
    private int _current = 100;

    public void TakeDamage(int amount)
    {
        _current -= amount;
        OnDamaged?.Invoke(_current);       // notify every subscriber, whoever they are
    }
}

public class HealthBarUI : MonoBehaviour
{
    [SerializeField] private Health _health;
    void OnEnable()  => _health.OnDamaged += UpdateBar;    // subscribe -- becomes an observer
    void OnDisable() => _health.OnDamaged -= UpdateBar;    // symmetric, mandatory (see Part IV)

    private void UpdateBar(int current) { /* update UI */ }
}
```

`Health` (the subject) has no idea `HealthBarUI` exists — it just invokes an event. Any number of other observers (a damage-number popup, an achievement tracker, a screen-shake controller) can subscribe to the same event with zero changes to `Health` itself. Unity additionally offers **UnityEvent**, an Inspector-serializable alternative to a plain C# `event` — letting designers wire up subscribers directly in the Editor without writing code — at the cost of being slower and less type-flexible than a native `event`; reach for `UnityEvent` specifically when non-programmers need to wire connections visually, and a plain `event` otherwise.

## Strategy Pattern

The **strategy pattern** extracts an algorithm (or a swappable piece of behaviour) into its own interchangeable object, letting you swap behaviour at runtime without touching the code that uses it — the same underlying idea as [OCP](../../chapter-18-solid-principles/02-ocp/), applied specifically to *behaviour* rather than *data shape*.

*A player ability system — before and after Strategy*

```csharp
// BEFORE -- a switch that must grow with every new ability
public class UnrefactoredAbility : MonoBehaviour
{
    public AbilityType Type;
    public void Use()
    {
        switch (Type)
        {
            case AbilityType.Fireball: /* fireball logic */ break;
            case AbilityType.Heal: /* heal logic */ break;
            // every new ability edits this switch
        }
    }
}

// AFTER -- Strategy: each ability is its own interchangeable object
public interface IAbilityStrategy
{
    void Use(GameObject caster);
}

public class FireballStrategy : IAbilityStrategy
{
    public void Use(GameObject caster) { /* fireball logic, self-contained */ }
}

public class HealStrategy : IAbilityStrategy
{
    public void Use(GameObject caster) { /* heal logic, self-contained */ }
}

public class Ability : MonoBehaviour
{
    [SerializeReference] private IAbilityStrategy _strategy;   // swappable at runtime
    public void Use() => _strategy.Use(gameObject);
}
```

Swapping `Ability`'s `_strategy` field at runtime (equipping a different weapon, learning a new spell) changes its behaviour with zero conditional logic inside `Ability` itself — a new ability is a new `IAbilityStrategy` implementation, never a new branch in an existing method.

**Trade-off:** Strategy adds one class per behaviour variant — proportionate once you have several genuinely swappable behaviours, unnecessary ceremony for one fixed, never-varying algorithm.

---

← [Previous: Creational Patterns](../01-creational-patterns/) · [↑ Chapter Index](../) · [Next: Structural Patterns →](../03-structural-patterns/)
