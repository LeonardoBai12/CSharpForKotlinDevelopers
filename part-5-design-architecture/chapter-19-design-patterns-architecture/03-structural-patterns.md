---
layout: default
title: "Structural Patterns"
parent: "Design Patterns & Architecture"
nav_order: 3
---

*Flyweight and the Dirty Flag pattern, with Unity C# examples*

Both patterns in this section are specifically about **memory and recomputation efficiency at scale** — a game-development concern that shows up far more forcefully in Unity (thousands of simultaneously-rendered instances, per-frame transform math) than in typical Kotlin/Android app code, which is why neither pattern appears in the Kotlin guide's own architecture chapter.

## Flyweight Pattern

The **flyweight pattern** minimizes memory usage by **sharing** the data common to many objects (their *intrinsic* state) rather than duplicating it per instance, while keeping only the data that genuinely differs per instance (their *extrinsic* state) separate. The canonical game-dev example: a forest of ten thousand trees. Every tree shares the same mesh, texture, and material — duplicating that data per tree would be enormously wasteful — but each tree has its own position, rotation, and scale.

*Without Flyweight — each tree duplicates its shared, intrinsic data*

```csharp
public class UnrefactoredTree : MonoBehaviour
{
    public Mesh Mesh;              // IDENTICAL for every tree -- wasteful to duplicate
    public Material Material;      // IDENTICAL for every tree -- wasteful to duplicate
    public Vector3 Position;       // genuinely unique per tree
}
```

*With Flyweight — shared intrinsic data lives once, extrinsic data stays per-instance*

```csharp
// The flyweight: shared, intrinsic data -- exactly ONE instance for the whole forest
public class TreeType
{
    public Mesh Mesh { get; }
    public Material Material { get; }
    public TreeType(Mesh mesh, Material material) => (Mesh, Material) = (mesh, material);
}

// Extrinsic (per-instance) data only -- references the shared flyweight
public struct TreeInstance
{
    public TreeType Type;          // a reference to the ONE shared TreeType
    public Vector3 Position;       // genuinely unique per tree
}

public class Forest : MonoBehaviour
{
    private readonly TreeType _oakType = new(oakMesh, oakMaterial);   // one shared instance
    private readonly List<TreeInstance> _trees = new();

    public void PlantTree(Vector3 position) =>
        _trees.Add(new TreeInstance { Type = _oakType, Position = position });
}
```

Ten thousand `TreeInstance` values now share exactly one `TreeType` object (one `Mesh`, one `Material`) rather than each holding its own copy — a direct, deliberate application of the [struct vs class](../../../part-1-language-data-structures/chapter-04-memory-hashing/) distinction from Part I: `TreeInstance` as a small `struct` holding only a reference plus a `Vector3` keeps the per-instance data itself lightweight, while the genuinely shared, heavier data (`TreeType`) is allocated exactly once.

> **Key Insight:**
>
> Unity's own **GPU instancing** and the `Graphics.DrawMeshInstanced` API are, conceptually, this exact pattern implemented at the rendering layer: many instances sharing one mesh/material, differentiated only by a per-instance transform — worth recognizing as the engine-level expression of the same idea this section builds by hand. Unity **Prefabs** share some of this spirit too (one template, many instances) but are a distinct pattern in their own right (closer to the Gang of Four's Prototype pattern) — a Prefab instance still gets its own full GameObject/Component set, where a true flyweight shares the heavy data itself, not just a creation template.

**Trade-off:** Flyweight adds a layer of indirection (every instance now looks up shared data through a reference) and only pays off when you have genuinely many instances sharing genuinely large common data — for a handful of unique objects, it's unnecessary structure.

## Dirty Flag Pattern

The **dirty flag** (or "dirty bit") pattern avoids expensive recomputation by tracking whether a piece of derived data is stale, recalculating it only when something has actually changed and it's actually needed again — trading a small bit of bookkeeping for skipping potentially expensive work on every frame it isn't required.

*Without a dirty flag — recomputing every frame, even when nothing changed*

```csharp
public class UnrefactoredTransformCache : MonoBehaviour
{
    void Update()
    {
        // Recalculates every single frame, even if position/rotation/scale
        // haven't changed since the last frame -- wasted work.
        var worldMatrix = ComputeExpensiveWorldMatrix();
        Render(worldMatrix);
    }
}
```

*With a dirty flag — recompute only when marked dirty*

```csharp
public class TransformCache : MonoBehaviour
{
    private Matrix4x4 _cachedMatrix;
    private bool _isDirty = true;

    public void SetPosition(Vector3 position)
    {
        transform.position = position;
        _isDirty = true;   // mark stale -- something actually changed
    }

    public Matrix4x4 GetWorldMatrix()
    {
        if (_isDirty)
        {
            _cachedMatrix = ComputeExpensiveWorldMatrix();   // only recompute when needed
            _isDirty = false;
        }
        return _cachedMatrix;
    }
}
```

`GetWorldMatrix()` recomputes only the first time it's called after something actually changed — every subsequent call, until the next mutation, returns the cached value for free. For an object that changes rarely but is read every frame (a static prop's world matrix, a UI layout that only recalculates on resize), this converts "expensive work every frame" into "expensive work only on the rare frame something actually changed."

> **Key Insight:**
>
> Dirty flags are a specific, narrower cousin of general **caching** — the difference is a dirty flag always caches *exactly one* derived value tied to *exactly one* source of truth (this object's own transform, in the example above), invalidated by a single boolean, where a general-purpose cache (a `Dictionary`-backed memoization, or the `ConcurrentDictionary`-based caches from [Part II](../../../part-2-performance-concurrency/chapter-08-concurrent-collections/)) typically handles many independent keyed values with more general invalidation rules. If you're caching one thing derived from one clearly-identifiable piece of mutable state, a dirty flag is usually the simpler, more direct tool than reaching for a full caching abstraction.

**Trade-off:** the pattern only pays off when the recomputation is genuinely expensive *and* the underlying data changes far less often than it's read — for cheap computations, the bookkeeping overhead of tracking dirtiness can exceed the cost of just recomputing every time.

---

← [Previous: Behavioral Patterns](../02-behavioral-patterns/) · [↑ Chapter Index](../) · [Next: MVP, MVVM & Clean Architecture →](../04-mvp-mvvm-architecture/)
