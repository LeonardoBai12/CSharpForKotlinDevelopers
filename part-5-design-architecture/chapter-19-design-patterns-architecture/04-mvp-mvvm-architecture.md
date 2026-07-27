---
layout: default
title: "MVP, MVVM & Clean Architecture"
parent: "Design Patterns & Architecture"
nav_order: 4
---

*MVP and MVVM in Unity/C#, and how Clean Architecture's layering translates outside of Android*

[Unity UI & Data Binding](../../../part-4-unity-application/chapter-13-unity-ui/) already established the core gap this section builds on: neither UGUI nor UI Toolkit auto-recomposes the way Jetpack Compose does, so MVP and MVVM remain load-bearing architectural patterns in Unity, formalizing the "state changed, now push it into the UI" wiring Compose handles invisibly. This section works through both patterns concretely, then zooms out to how Clean Architecture's layering — domain, data, presentation — applies to a Unity project as a whole.

## Model-View-Presenter (MVP)

**MVP** splits a screen into three roles: the **Model** (data/business logic), the **View** (a thin, passive UI layer that does nothing but display what it's told and forward user input), and the **Presenter** (the coordinator translating between the two — the only piece that contains actual logic). The defining trait, and the reason it fits Unity's imperative UI systems well: the View is deliberately "dumb" — it exposes an interface the Presenter drives, and contains no decision-making of its own.

*A Health interface as the View contract — the Presenter drives it, never the reverse*

```csharp
public interface IHealthView
{
    void SetHealthText(string text);
    void SetHealthBarFill(float normalizedValue);
}

public class HealthView : MonoBehaviour, IHealthView
{
    [SerializeField] private TMP_Text _healthText;
    [SerializeField] private Image _healthBarFill;

    public void SetHealthText(string text) => _healthText.text = text;
    public void SetHealthBarFill(float normalizedValue) => _healthBarFill.fillAmount = normalizedValue;
}

public class HealthPresenter
{
    private readonly IHealthView _view;
    private readonly int _maxHealth;
    private int _currentHealth;

    public HealthPresenter(IHealthView view, int maxHealth)
    {
        _view = view;
        _maxHealth = _currentHealth = maxHealth;
        Refresh();
    }

    public void TakeDamage(int amount)
    {
        _currentHealth = Mathf.Max(0, _currentHealth - amount);
        Refresh();   // Presenter decides WHAT the view shows; View just displays it
    }

    private void Refresh()
    {
        _view.SetHealthText($"{_currentHealth}/{_maxHealth}");
        _view.SetHealthBarFill((float)_currentHealth / _maxHealth);
    }
}
```

Because `HealthPresenter` depends only on the `IHealthView` **abstraction** — a direct application of [DIP](../../chapter-18-solid-principles/05-dip/) — it can be unit-tested with a fake `IHealthView` that has no Unity Editor/PlayMode dependency at all, exactly the testing win [Testing](../../chapter-20-testing/01-testing-fundamentals/) covers for Unity's own EditMode tests: presenter logic runs and is verifiable as plain C#, entirely independent of any actual rendered UI.

**Trade-off:** MVP adds a layer of indirection (an interface plus a coordinating class) per screen — proportionate once a screen's logic is nontrivial, unnecessary ceremony for a single label that only ever displays one static value.

## Model-View-ViewModel (MVVM)

**MVVM** is a close cousin of MVP with one structural difference: rather than a Presenter actively pushing values into a passive View through explicit method calls, a **ViewModel** exposes observable properties, and the View **binds** to them — the View pulls (or is automatically pushed) updates through a binding mechanism rather than the coordinator calling `view.SetHealthText(...)` directly.

Unity 6's UI Toolkit introduced first-class **data binding** support, narrowing (though not eliminating — see [Unity UI & Data Binding](../../../part-4-unity-application/chapter-13-unity-ui/)) the gap with Compose's automatic reactivity: a UI Toolkit element can bind directly to a C# property, and the binding system propagates changes without you manually writing the push.

*A ViewModel with observable state, bound (not manually pushed) into UI Toolkit*

```csharp
public class HealthViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    private int _current;
    public int Current
    {
        get => _current;
        private set
        {
            _current = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Current)));
        }
    }

    public void TakeDamage(int amount) => Current = Mathf.Max(0, Current - amount);
}
```

```
<!-- UI Toolkit UXML/data-binding declaration, conceptually: -->
<!-- a Label's text binds to HealthViewModel.Current, no manual push needed -->
```

| | MVP | MVVM |
| --- | --- | --- |
| Who updates the View? | The Presenter, explicitly, via method calls | The View, via a binding to the ViewModel's observable properties |
| View's role | Passive, driven entirely by the Presenter | Still fairly passive, but subscribes/binds rather than being called |
| Testability | Presenter tested via a fake `IView` | ViewModel tested directly — no view dependency at all |
| Best fit | UGUI (no native binding system) | UI Toolkit (has a native binding system, closer to Compose in spirit) |

> **Interview Tip:**
>
> If asked which to choose for a new Unity screen: MVP is the safer, more universally-applicable default (it works identically whether you're using UGUI or UI Toolkit, since it requires no framework-level binding support), where MVVM pays off specifically when you're building on UI Toolkit and want to lean on its native data-binding rather than hand-writing the Presenter's push logic yourself.

## Clean Architecture — the Same Three Layers, Outside of Android

The domain/data/presentation layering from Robert C. Martin's Clean Architecture, and the Kotlin guide's own treatment of it, applies to a Unity/C# project with almost no conceptual change — only the concrete frameworks living in each outer layer differ.

| Layer | Android/Kotlin | Unity/C# |
| --- | --- | --- |
| Domain (innermost, no framework knowledge) | Plain Kotlin entities, use cases, repository interfaces | Plain C# entities, use cases, repository interfaces — genuinely framework-free, can even avoid referencing `UnityEngine` at all |
| Data (implements domain's abstractions) | Retrofit, Room, DataStore | A save-file service, a REST client, PlayerPrefs — implementing the domain's repository interfaces |
| Presentation (UI layer) | Jetpack Compose / ViewModel | MonoBehaviours + MVP/MVVM, as covered above |

The dependency rule — **source-code dependencies point inward only** — holds identically: a Unity `Core.Domain` [Assembly Definition](../../chapter-17-project-assembly-structure/03-unity-assembly-definitions/) that declares no reference to `UnityEngine` makes it a **compile error** for domain logic to accidentally depend on a `MonoBehaviour`, `GameObject`, or any other engine type — the exact same enforced-by-the-build-system guarantee the Kotlin guide describes for a Gradle `domain` module with no Android dependency. This is a genuinely achievable, worthwhile goal in Unity specifically because plain C# classes (not deriving from `MonoBehaviour`) are completely usable outside any Unity-specific context, letting core game rules be unit-tested as ordinary C# with no Unity Editor or PlayMode runtime required at all — covered concretely in [Testing](../../chapter-20-testing/01-testing-fundamentals/).

> **Key Insight:**
>
> The single biggest practical payoff of applying Clean Architecture in Unity specifically: game rules that don't need to touch the engine (damage calculations, inventory logic, scoring, save-data shape) can be written and tested as plain C#, completely decoupled from `MonoBehaviour`/GameObject lifecycles — meaning that logic runs instantly in a regular unit test, rather than requiring a slower PlayMode test or manual Play-button testing in the Editor. This mirrors precisely why the Kotlin guide pushes business logic into a plain-Kotlin domain module: fast, framework-free tests are the direct reward for a disciplined dependency direction.

---

← [Previous: Structural Patterns](../03-structural-patterns/) · [↑ Chapter Index](../)
