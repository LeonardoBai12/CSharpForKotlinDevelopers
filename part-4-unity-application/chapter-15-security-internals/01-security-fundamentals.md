---
layout: default
title: "Security Fundamentals"
parent: "Unity Security & Engine Internals"
nav_order: 1
---

*Save-data integrity, anti-cheat basics, and code obfuscation in Unity/IL2CPP builds, compared with the Android security model*

The Kotlin guide's Android Security chapter centers on protecting a network-connected app's data and secrets from a hostile *user's own device* — the same threat model Unity games face, but with one twist that reshapes the whole picture: in a single-player or client-authoritative multiplayer game, **the player themselves is frequently the adversary**, motivated to cheat rather than merely to attack the app. The fundamentals (never trust the client, encrypt what's sensitive, assume decompilation is possible) transfer directly; the specific things being protected and attacked shift toward game state.

## The Core Rule, Unchanged: Never Trust the Client

Exactly as the Kotlin guide insists that server-side validation is non-negotiable for anything security-relevant, the first rule of Unity/game security is identical: **client-side checks are a UX nicety, not a security boundary.** A skilled attacker can decompile, memory-edit, or fully replace the client binary, so any rule that must actually hold — currency balances, match results, unlockable content — has to be validated server-side, regardless of how much client-side obfuscation or anti-tamper code you add on top.

> **Key Insight:**
>
> This is the same lesson in a different costume: Android's security model already assumes a hostile device (rooted phones, repackaged APKs, Frida-based runtime hooking) and pushes anything that truly matters — payment validation, entitlement checks — to a server you control. Unity/game security assumes the identical hostile-client posture; the only difference is the *specific* things at risk (in-game currency and match integrity, rather than user PII and payment tokens) and how directly players are incentivized to attack their own device (a cheater has a much stronger personal motive to modify their own game client than an Android user typically has to attack their own banking app).

## Code Protection — IL2CPP as a De Facto Obfuscation Layer

As established in [The Compilation Pipeline](../../chapter-11-compilation-pipeline/), **IL2CPP ships compiled native code rather than readable IL** — which means choosing IL2CPP over Mono for a release build is, incidentally, also a real security decision: reverse-engineering a native binary is a meaningfully higher bar than decompiling IL bytecode back to close-to-original C#. This has no precise Android/Kotlin parallel, since Android's equivalent obfuscation step (R8/ProGuard, covered in the Kotlin guide's compilation chapter) operates on the DEX bytecode itself — renaming, inlining, and stripping — rather than choosing a fundamentally different, harder-to-decompile output format the way switching scripting backends does.

For teams that must ship on Mono (or want an extra layer even under IL2CPP), dedicated **C# obfuscation tools** (renaming symbols, encrypting embedded strings, flattening control flow) play the same role .NET/Java obfuscators always have — conceptually identical to what R8's more aggressive optimization/renaming passes do to Kotlin bytecode, just applied to a different intermediate format.

## Save-Data Integrity

Local save files are, by default, exactly as trustworthy as any other file on a device the *player* controls — meaning a naive plaintext JSON save file is trivially editable with a text editor. The standard mitigation mirrors the Kotlin guide's data-at-rest advice precisely: encrypt save data (commonly AES) before writing it to disk, and — for values where tamper-*detection* matters more than tamper-*prevention* (a leaderboard score, a currency balance) — pair encryption with an integrity check (an HMAC or checksum stored alongside the data) so a modified file is at least detectable, even if a sufficiently motivated attacker could eventually still defeat it.

*Save data — encrypt at rest, the same instinct as Android's EncryptedSharedPreferences*

```csharp
public class SecureSaveService
{
    private readonly byte[] _key;   // in practice, derived/stored more carefully than shown here

    public void Save(PlayerData data)
    {
        var json = JsonUtility.ToJson(data);
        var encrypted = Encrypt(json, _key);   // AES, conceptually the same idea as
        File.WriteAllBytes(SavePath, encrypted); // Android's EncryptedSharedPreferences/EncryptedFile
    }

    public PlayerData Load()
    {
        var encrypted = File.ReadAllBytes(SavePath);
        var json = Decrypt(encrypted, _key);
        return JsonUtility.FromJson<PlayerData>(json);
    }
}
```

> **Interview Tip:**
>
> The honest caveat to give alongside this pattern, exactly as the Kotlin guide gives for Android's own data-at-rest encryption: encryption keys embedded in a shipped client binary are themselves discoverable by a sufficiently motivated attacker — encrypting a local single-player save file raises the bar against casual editing, but it is not a substitute for server-side validation of anything that must hold up against a determined cheater (leaderboards, competitive matchmaking, purchasable currency).

## Anti-Cheat — a Layered, Never-Complete Defense

Because client-side detection alone is fundamentally defeatable (a cheater who fully controls their own device can eventually patch around any single client-side check), real anti-cheat systems combine several imperfect layers rather than relying on one: **IL2CPP** (raising the reverse-engineering bar), **obfuscation** (slowing down static analysis), **server-side validation** (the only layer that's actually authoritative), and **runtime anomaly detection** (server-side heuristics flagging statistically implausible play — impossible speeds, impossible resource growth). This "defense in depth, assume any single layer can be broken" posture is the identical philosophy behind Android's own layered security model (network security config + certificate pinning + root detection + server-side validation, none of which alone is sufficient) — just aimed at a different specific threat.

| Layer | What it protects against | Android parallel |
| --- | --- | --- |
| IL2CPP / obfuscation | Casual reverse-engineering, static analysis | R8/ProGuard renaming and shrinking |
| Encrypted save data | Casual local save-file editing | EncryptedSharedPreferences / EncryptedFile |
| Server-side validation | Anything an attacker could fake by modifying the client | Server-side validation of any client-asserted state (never trust client input) |
| Runtime anomaly detection | Sophisticated cheats that pass individual checks | Fraud/anomaly detection on backend telemetry |

---

[↑ Chapter Index](../) · [Next: Engine Internals →](../02-engine-internals/)
