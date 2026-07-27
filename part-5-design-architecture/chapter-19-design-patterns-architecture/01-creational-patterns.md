---
layout: default
title: "Creational Patterns"
parent: "Design Patterns & Architecture"
nav_order: 1
---

*Factory, Object Pool, and Singleton, with Unity C# examples*

This chapter, and the three that follow it in this section, draw their patterns and code examples primarily from Unity's own "Level up your code with design patterns and SOLID" e-book (2024) — the same source referenced throughout this guide's introduction. These are Gang of Four-style patterns (plus a couple of game-specific additions), so the underlying ideas transfer from any object-oriented language, but the examples here are Unity-native, not translations from the Kotlin guide's own GoF chapter.

## Factory Pattern

A **factory** is a dedicated object responsible for creating other objects — encapsulating the details of construction so the rest of the codebase doesn't need to know them. This matters especially in games, where you frequently need to spawn a variety of things at runtime without knowing in advance exactly what or how many.

*IProduct + an abstract Factory — new product types plug in without touching existing factories*

```csharp
public interface IProduct
{
    string ProductName { get; set; }
    void Initialize();
}

public abstract class Factory : MonoBehaviour
{
    public abstract IProduct GetProduct(Vector3 position);
}

public class ProductA : MonoBehaviour, IProduct
{
    [SerializeField] private string _productName = "ProductA";
    public string ProductName { get => _productName; set => _productName = value; }
    private ParticleSystem _particles;

    public void Initialize()
    {
        gameObject.name = _productName;
        _particles = GetComponentInChildren<ParticleSystem>();
        _particles?.Play();
    }
}

public class ConcreteFactoryA : Factory
{
    [SerializeField] private ProductA _productPrefab;

    public override IProduct GetProduct(Vector3 position)
    {
        var instance = Instantiate(_productPrefab.gameObject, position, Quaternion.identity);
        var product = instance.GetComponent<ProductA>();
        product.Initialize();
        return product;
    }
}
```

Each product owns its own construction/initialization logic (`ProductA` plays a particle effect; a hypothetical `ProductB` might play a sound instead); the factory itself stays short, knowing only to call `Initialize()` without caring about a product's internals. Adding a new product type means writing a new `IProduct` implementation and, if needed, a new `Factory` subclass — existing factories and products are never touched, directly applying [OCP](../../chapter-18-solid-principles/02-ocp/).

**Trade-off:** the pattern pays off once you have a genuine variety of products to construct; for one or two simple prefab spawns, the extra interface/abstract-class ceremony is more structure than the problem needs.

## Object Pool Pattern

Frequently instantiating and destroying GameObjects — bullets, particles, enemies — triggers repeated garbage collection, which, as [Engine Internals](../../../part-4-unity-application/chapter-15-security-internals/02-engine-internals/) covers, can cause visible frame-time spikes given Unity's non-generational Boehm GC. The **object pool** pattern sidesteps this: pre-create a fixed batch of objects up front, then **reuse** them by activating/deactivating rather than instantiating/destroying.

*A stack-based object pool — the mechanics underneath Unity's own built-in pooling*

```csharp
public class ObjectPool : MonoBehaviour
{
    [SerializeField] private int _initPoolSize;
    [SerializeField] private PooledObject _objectToPool;
    private Stack<PooledObject> _stack;

    void Start()
    {
        _stack = new Stack<PooledObject>();
        for (int i = 0; i < _initPoolSize; i++)
        {
            var instance = Instantiate(_objectToPool);
            instance.Pool = this;
            instance.gameObject.SetActive(false);
            _stack.Push(instance);
        }
    }

    public PooledObject GetPooledObject()
    {
        if (_stack.Count == 0)
        {
            var newInstance = Instantiate(_objectToPool);
            newInstance.Pool = this;
            return newInstance;
        }
        var next = _stack.Pop();
        next.gameObject.SetActive(true);
        return next;
    }

    public void ReturnToPool(PooledObject pooledObject)
    {
        _stack.Push(pooledObject);
        pooledObject.gameObject.SetActive(false);
    }
}

public class PooledObject : MonoBehaviour
{
    public ObjectPool Pool { get; set; }
    public void Release() => Pool.ReturnToPool(this);
}
```

Unity ships a built-in version of this exact pattern via `UnityEngine.Pool` (`ObjectPool<T>`, available since Unity 2021 LTS), which additionally supports a `maxSize` cap (auto-destroying excess pooled objects) and a `collectionCheck` flag that throws in the Editor if you accidentally return an object already in the pool — worth reaching for over hand-rolling your own pool unless you specifically need to understand or customize the underlying mechanics.

**Trade-off:** pooling trades memory for smoothness — a pool holds its full capacity in memory even when mostly unused, and sizing it correctly (too small causes fallback allocations under load, too large wastes memory) takes real tuning.

## Singleton Pattern

A **singleton** ensures a class has exactly one instance and provides global access to it — useful for genuinely single, coordinating objects like a `GameManager` or `AudioManager`. It's also, per the Gang of Four's own later reputation and *Game Programming Patterns*' explicit framing, one of the most maligned patterns in the field, precisely because its ease of use invites overuse.

*A generic, persistent, lazily-instantiated singleton base*

```csharp
public class Singleton<T> : MonoBehaviour where T : Component
{
    private static T _instance;
    public static T Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = FindFirstObjectByType<T>();
                if (_instance == null)
                {
                    var go = new GameObject(typeof(T).Name);
                    _instance = go.AddComponent<T>();
                    DontDestroyOnLoad(go);
                }
            }
            return _instance;
        }
    }

    public virtual void Awake()
    {
        if (_instance == null)
        {
            _instance = this as T;
            DontDestroyOnLoad(gameObject);
        }
        else
        {
            Destroy(gameObject);   // enforce exactly one instance
        }
    }
}

public class GameManager : Singleton<GameManager> { /* ... */ }
// Usage anywhere: GameManager.Instance.SomeMethod();
```

Making the base class **generic** lets any `MonoBehaviour` become a singleton by simply inheriting `Singleton<T>`, rather than duplicating the "check for an existing instance, destroy duplicates" boilerplate per manager class. `DontDestroyOnLoad` solves the problem a naive singleton has of being destroyed on every scene load — the closest Unity concept, notably, to something surviving a screen transition the way an Android `Application`-scoped singleton survives Activity transitions.

**The honest downside, unchanged from any language:** singletons introduce global, hidden state — they make unit testing harder (tests should be independent, and a singleton's mutable global state leaks between them), encourage tight coupling (directly opposing [DIP](../../chapter-18-solid-principles/05-dip/)), and hide dependencies that would otherwise be visible in a constructor or method signature. They remain a defensible, pragmatic choice for small projects and genuinely singular manager objects; reserve them deliberately, and don't reach for one by default.

---

[↑ Chapter Index](../) · [Next: Behavioral Patterns →](../02-behavioral-patterns/)
