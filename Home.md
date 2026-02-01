# RimMetrics Wiki

Welcome to the RimMetrics wiki. This guide covers how to extend the mod, register new stats, and integrate with the public event API.

## Getting Started

- **Registering Stats** – Add new stats and display them in the UI.
- **Subscribing to Stat Events** – Listen to stat updates and react to changes.
- **Creating a ModCompat Class** – Add optional integrations for other mods.

## Quick Links

- `Registering-Stats.md`
- `Subscribing-To-Events.md`
- `Creating-ModCompat.md`

## Using RimMetrics in Another Mod

If you want to integrate with RimMetrics:

1. Add `sk.rimmetrics` as a dependency in your `About.xml` so it loads before your mod. Example:

```xml
<modDependencies>
    <li>
        <packageId>sk.rimmetrics</packageId>
        <displayName>RimMetrics</displayName>
    </li>
</modDependencies>
```

2. Reference `RimMetrics.dll` in your project so you can call the public APIs (`StatRegistry`, `StatUpdateEvents`, etc.).
3. Guard any integration code with `ModsConfig.IsActive(\"sk.rimmetrics\")` so your mod still loads if RimMetrics isn’t present.

Minimal example:

```csharp
if (ModsConfig.IsActive(\"sk.rimmetrics\"))
{
    StatRegistry.Register(\"PAWN_MY_STAT\", StatCategory.MISC_EVENTS);
    StatUpdateEvents.StatUpdated += evt => { /* react */ };
}
```
