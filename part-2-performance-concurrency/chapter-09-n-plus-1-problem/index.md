---
layout: default
title: "The N+1 Problem"
parent: "Part II — Performance & Concurrency Theory"
nav_order: 3
has_children: true
---

*Query batching and eager/lazy loading with Entity Framework Core's Include/ThenInclude — the same problem Room solves on Android*

The N+1 problem is not a Kotlin/Android-specific anti-pattern — it's a property of how ORMs and network APIs generally shape data access, so it reappears in the .NET/C# world in exactly the same two places: between frontend and backend (API calls), and between backend and database (ORM queries). The theory, the diagnosis, and the fixes all transfer; only the concrete tool names change.

## N+1 on the Network — Frontend to Backend

Identical shape to the Kotlin guide's example: one request for a list, then one additional request per item.

*The N+1 pattern — 50 users with their posts, C#/ASP.NET Core client*

```csharp
// Request 1 -- fetch the user list
var users = await httpClient.GetFromJsonAsync<User[]>("/users");

// Requests 2..51 -- one per user
var allPosts = new List<Post>();
foreach (var user in users)
{
    var posts = await httpClient.GetFromJsonAsync<Post[]>($"/users/{user.Id}/posts");
    allPosts.AddRange(posts);
}
// Total: 51 requests x ~100ms = ~5 seconds of serial latency,
// plus 50 extra connections and 50x the backend CPU cost.
```

The historical driver is identical too: server-side-rendered apps (classic ASP.NET, Razor Pages rendering the full page server-side) kept N+1 internal to the server and invisible on the wire; the shift toward SPA frontends (Blazor WebAssembly, React/Angular calling a Web API) pushed that same N+1 shape onto the public network, making it both more visible and more expensive.

## Solution 1 — Batch IDs (the 1+1 Pattern)

*Batch IDs — two requests total*

```csharp
var users = await httpClient.GetFromJsonAsync<User[]>("/users");
var ids = string.Join(",", users.Select(u => u.Id));
var posts = await httpClient.GetFromJsonAsync<Post[]>($"/posts?userIds={ids}");

// Same limitation as always: GET URL length limits.
//   Alternative: POST /posts/batch with a JSON body of IDs.
// Same new problem: how do you paginate the nested posts per user?
```

The pagination dead-end is identical to the Kotlin guide's: batching fixes the request count but not the "how much nested data comes back" question, which is exactly what motivates a BFF or GraphQL.

## Solution 2 — BFF (Backend For Frontend)

Conceptually and practically identical in .NET — an ASP.NET Core minimal API or controller endpoint purpose-built for one screen's exact data shape, returned in a single response.

*BFF — a purpose-built ASP.NET Core minimal API endpoint*

```csharp
app.MapGet("/users-with-posts", async (AppDbContext db) =>
    await db.Users
        .Include(u => u.Posts)
        .Select(u => new { u.Id, u.Name, u.Posts })
        .ToListAsync());

// Frontend: 1 request, gets everything.
// Same cost as the Kotlin guide flags: as screens multiply, the backend
// accumulates many tightly-coupled, hard-to-maintain endpoints.
```

## Solution 3 — GraphQL

GraphQL is not tied to any one backend language — the .NET ecosystem has first-class GraphQL server libraries (HotChocolate being the dominant one), and the query language a frontend sends is identical regardless of whether the backend is Node, Kotlin/Ktor, or ASP.NET Core.

*GraphQL — same query shape, any backend language*

```graphql
query {
  users {
    id
    name
    posts {          # nested relation, resolved server-side
      title
      comments {     # arbitrarily deep nesting
        body
      }
    }
  }
}
```

## N+1 in the Backend — EF Core Lazy Loading

**Entity Framework Core** is .NET's dominant ORM — the direct parallel to Room/SQLDelight in the Kotlin/Android world, and to Hibernate in the Java world. It exhibits the identical lazy-loading N+1 trap, for the identical underlying reason: the ORM defers related-entity queries until you actually touch the navigation property, and it has no way to know in advance whether that touch will happen inside a loop.

*EF Core lazy loading — the hidden N+1, same shape as Room's*

```csharp
var users = await db.Users.ToListAsync();     // Query 1: SELECT * FROM Users
foreach (var user in users)
{
    Console.WriteLine(user.Name);              // OK -- already in memory
    foreach (var post in user.Posts)           // EF Core fires a NEW query per user:
    {                                            //   SELECT * FROM Posts WHERE UserId = ?
        Console.WriteLine(post.Title);
    }
}
// 1 query for users + N queries for posts = N+1.
// 100 users -> 101 round trips, 101 connections held open.
```

> **Key Insight:**
>
> Same as the Kotlin guide's framing: lazy loading isn't a bug, it's a deliberate default that's efficient for single-record access and only becomes N+1 the moment it's combined with iteration over a collection — a distinction the ORM has no way to make for you at query-authoring time, in EF Core exactly as in Room.

### Backend Fix — Eager Loading with Include/ThenInclude

EF Core's `Include`/`ThenInclude` is the direct syntactic parallel to Room's `@Relation`-based eager fetch, or Django's `prefetch_related` — telling the ORM up front what related data you need, collapsing N+1 into one or two queries.

*EF Core eager loading — the direct fix, same shape as Room's approach*

```csharp
// Eager loading -- 1 query, a SQL JOIN under the hood
var users = await db.Users
    .Include(u => u.Posts)              // fetch Posts alongside Users
        .ThenInclude(p => p.Comments)   // and Comments alongside each Post
    .ToListAsync();

// Split query mode -- 2 queries instead of one big JOIN, useful when the
// JOIN would otherwise multiply row counts (the "cartesian explosion" problem)
var users2 = await db.Users
    .Include(u => u.Posts)
    .AsSplitQuery()
    .ToListAsync();
```

`AsSplitQuery()` is worth flagging as a genuinely EF-Core-specific tool with no direct Room/Kotlin equivalent: EF Core defaults to collapsing an `Include` chain into a single SQL `JOIN`, which can multiply row counts when a user has many posts *and* many other included collections at once (a "cartesian explosion"). `AsSplitQuery()` tells EF Core to issue separate `SELECT` statements instead — still far better than N+1, but avoiding the JOIN-multiplication problem specifically.

## Cache-Aside — When N+1 Meets ConcurrentDictionary

The exact same pattern from [Concurrent Collections](../../chapter-08-concurrent-collections/), applied to eliminating repeat calls to an external API with no batch endpoint.

*Cache-aside with per-key locking — the C# parallel to Kotlin's per-key Mutex*

```csharp
public class PokemonBff
{
    private readonly ConcurrentDictionary<int, PokemonData> _cache = new();
    private readonly ConcurrentDictionary<int, SemaphoreSlim> _locks = new();

    public async Task<PokemonData> GetPokemonAsync(int id)
    {
        if (_cache.TryGetValue(id, out var cached)) return cached;   // fast path: O(1) hit

        var gate = _locks.GetOrAdd(id, _ => new SemaphoreSlim(1, 1));
        await gate.WaitAsync();
        try
        {
            if (_cache.TryGetValue(id, out cached)) return cached;   // double-check inside lock
            var data = await pokeApi.FetchByIdAsync(id);              // exactly one network call
            _cache[id] = data;
            return data;
        }
        finally
        {
            gate.Release();
        }
    }
}
```

`SemaphoreSlim` (used with `WaitAsync`/`Release`) is C#'s async-friendly mutual-exclusion primitive — the direct parallel to Kotlin coroutines' `Mutex`/`withLock`, and covered in depth alongside cancellation in [Part III](../../../part-3-async-csharp/chapter-10-async-await/03-cancellation-exceptions/). C#'s built-in `lock` keyword, notably, **cannot** wrap an `await` — attempting to `await` inside a `lock` block is a compile error, which is precisely why cache-aside code reaches for `SemaphoreSlim` instead, rather than the more familiar `lock`.

## Solution Comparison

| Strategy | Requests | Setup cost | Best for |
| --- | --- | --- | --- |
| N+1 (naive) | N+1 | Zero | Nothing — always avoid |
| Batch IDs (1+1) | 2 | Low | Simple cases, small ID lists |
| BFF / specialised endpoint | 1 | Medium | Stable screens, known shape |
| GraphQL | 1 | High | Many screens, evolving UI |
| EF Core `Include`/`ThenInclude` | 1–2 | Minimal | Backend ORM — always prefer |
| Raw SQL `JOIN` | 1 | Low | Backend — maximum control |
| Cache-aside | 0* | Medium | External APIs, repeated lookups |

\* Cache-aside costs one request on the first access per item; every subsequent access is O(1) from local memory.

---

[↑ Chapter Index](../)
