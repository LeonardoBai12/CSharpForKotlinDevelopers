---
layout: default
title: "Async Streams"
parent: "Async & Await"
nav_order: 4
---

*IAsyncEnumerable&lt;T&gt; and await foreach as the parallel to Kotlin Flow*

## IAsyncEnumerable&lt;T&gt; — Cold Streams, Same Idea as Flow

`IAsyncEnumerable<T>`, produced with `yield return` inside an `async` iterator method and consumed with `await foreach`, is C#'s parallel to Kotlin's cold `Flow`: a sequence that emits values over time, asynchronously, pulled by whoever's iterating it — not pushed eagerly.

*A basic async stream — the direct parallel to a basic flow { }*

```csharp
async IAsyncEnumerable<int> CountAsync()
{
    yield return 1;
    await Task.Delay(100);
    yield return 2;
    await Task.Delay(100);
    yield return 3;
}

await foreach (var value in CountAsync())
{
    Console.WriteLine(value);   // prints 1, 2, 3
}
```

```kotlin
flow {
    emit(1)
    delay(100)
    emit(2)
    delay(100)
    emit(3)
}.collect { value ->
    println(value)   // prints 1, 2, 3
}
```

Like a cold `Flow`, an `IAsyncEnumerable<T>` doesn't start running until you actually iterate it, and each separate `await foreach` over the same method call re-runs the method from the top — the identical "cold means a fresh execution per collector" behaviour the Kotlin guide describes for `flow { }`.

## Where the Parallel Runs Out — No Operators, No Hot Streams

This is the most important honest gap to flag in the entire guide, not just this section: **`IAsyncEnumerable<T>` on its own is far thinner than Kotlin's `Flow` family.** The BCL gives you the type and the `await foreach` consumption syntax, and that's essentially it — no built-in `Select`/`Where` for async streams (LINQ's `Select`/`Where` extension methods target `IEnumerable<T>`, not `IAsyncEnumerable<T>`, without pulling in an extra package), and, more importantly, **nothing in the BCL corresponding to `StateFlow` or `SharedFlow` at all.**

| Kotlin | Closest C# equivalent | Gap |
| --- | --- | --- |
| `Flow` (cold) | `IAsyncEnumerable<T>` | Close match |
| `.map { }` / `.filter { }` on a Flow | LINQ operators — **require the separate `System.Linq.Async` NuGet package** | Not in the BCL by default |
| `StateFlow` (hot, always holds a value) | No BCL equivalent | See below |
| `SharedFlow` (hot, replayable events) | No BCL equivalent | See below |
| `callbackFlow { }` | No BCL equivalent | Closest is manually wrapping an event in a `TaskCompletionSource`-based adapter |

> **Key Insight:**
>
> If someone asks "what's the C# equivalent of `StateFlow`," the honest, correct answer is: there isn't one in the base class library. `IAsyncEnumerable<T>` only covers the cold-stream half of Kotlin's Flow story. The hot, always-has-a-current-value, multi-subscriber behaviour of `StateFlow`/`SharedFlow` is covered in C# by a different, older toolset entirely — not a stream type, but the property-change-notification and eventing system the rest of this section covers.

## The Hot-State Substitute: INotifyPropertyChanged and event

Where Kotlin reaches for `StateFlow` to expose observable UI state from a ViewModel, idiomatic C# (in WPF, MAUI, and most non-Unity C# UI frameworks) reaches for the **`INotifyPropertyChanged`** interface — a property setter that raises a `PropertyChanged` event whenever its value changes, which the UI binding system subscribes to.

*INotifyPropertyChanged — the conventional C# parallel to StateFlow's "observable current value"*

```csharp
public class UserViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    private UiState _state = UiState.Loading;
    public UiState State
    {
        get => _state;
        private set
        {
            _state = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(State)));
        }
    }

    public void Refresh() => State = UiState.Loading;
}
```

```kotlin
class UserViewModel : ViewModel() {
    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state: StateFlow<UiState> = _state.asStateFlow()

    fun refresh() {
        _state.value = UiState.Loading
    }
}
```

For one-shot **events** — the role Kotlin's `SharedFlow` plays for navigation commands, toasts, and snackbars — idiomatic C# reaches for a plain **`event`** (C#'s built-in delegate-based publish/subscribe mechanism, itself worth knowing as a language feature with no single-keyword Kotlin equivalent — the closest Kotlin gets is a manually-maintained list of listener lambdas, or exactly the `SharedFlow` pattern this section is comparing against).

*A plain C# event — the parallel to SharedFlow for one-time events*

```csharp
public class SaveViewModel
{
    public event Action<string>? ShowToast;
    public event Action? NavigateBack;

    public async Task SaveAsync()
    {
        await repository.SaveAsync();
        ShowToast?.Invoke("Saved");
        NavigateBack?.Invoke();
    }
}
```

```kotlin
private val _events = MutableSharedFlow<Event>()
val events: SharedFlow<Event> = _events.asSharedFlow()

fun saveData() {
    viewModelScope.launch {
        repository.save()
        _events.emit(Event.ShowToast("Saved"))
        _events.emit(Event.NavigateBack)
    }
}
```

## Reaching for More: System.Reactive (Rx.NET)

If you genuinely need Flow-style composable operators over a hot stream — `combine`, `flatMapLatest`, `debounce`, and the like — the tool the .NET ecosystem reaches for is **System.Reactive** (Rx.NET), a separate, mature NuGet package implementing the Reactive Extensions pattern (`IObservable<T>`/`IObserver<T>`), historically the *origin* of the reactive-streams idea that eventually influenced Kotlin's own Flow design. It's a real, widely-used answer to the gap above — just not one baked into the language or the BCL the way `Flow` is baked into `kotlinx.coroutines`.

> **Interview Tip:**
>
> The honest positioning to give, if asked to summarize this whole section: `IAsyncEnumerable<T>` covers cold, pull-based async sequences reasonably well. For hot, observable state, plain C# leans on `INotifyPropertyChanged`/`event` (older, more ceremonious, but zero extra dependencies) or System.Reactive (richer operators, an added package). There is no single BCL type that plays the unified role Kotlin's `Flow`/`StateFlow`/`SharedFlow` family plays — this is one of the few places where Kotlin's standard tooling is genuinely more cohesive than C#'s out of the box.

---

← [Previous: Cancellation & Exceptions](../03-cancellation-exceptions/) · [↑ Chapter Index](../) · [Next: Channels →](../05-channels/)
