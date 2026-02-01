# Registering Stats

This page explains how to register new stats in RimMetrics so they show up in the UI and participate in game totals.

## Where to Register

Call `StatRegistry.Register(...)` during your mod init (or from a compat class) so the stat metadata is available before stats are used.

Typical place:
- In a `ModCompat` implementation `Init()` method.
- In your mod startup code before any stat increments happen.

## Basic Registration

```csharp
StatRegistry.Register(
    "PAWN_MY_STAT",
    StatCategory.COMBAT,
    displayOrder: 0,
    source: StatSource.Manual,
    statValueType: StatValueType.Int,
    hasKey: false);
```

Key parameters:
- `typeId`: string identifier for the stat.
- `category`: one of `StatCategory.*` values.
- `statValueType`: `StatValueType.Int` or `StatValueType.Float`.
- `hasKey`: set `true` if this is a keyed stat.
- `source`: `Manual`, `RecordDef`, or `CalculatedStat`.

## Keyed Stats

Keyed stats allow multiple entries under one stat ID (example: by weapon def, by infusion label, etc.).

```csharp
StatRegistry.Register(
    "PAWN_MY_STAT_BY_THING",
    StatCategory.EQUIPMENT,
    hasKey: true);
```

When incrementing:
```csharp
comp.IncrementTotalInt("PAWN_MY_STAT_BY_THING", thingDef.defName);
```

## Game Totals (Auto-Generated)

When you register a **pawn** stat with `typeId` starting with `PAWN_`, RimMetrics auto-registers a matching game stat `GAME_...` unless you set `autoRegisterGameStat: false`.

Example:
```csharp
StatRegistry.Register("PAWN_MY_STAT", StatCategory.MISC_EVENTS);
// Auto creates GAME_MY_STAT
```

If you register a stat that is already a `GAME_` stat, set `statType: StatType.GAME` and `autoRegisterGameStat: false` as needed.

## Sources

- `StatSource.Manual` – you increment or set values yourself.
- `StatSource.RecordDef` – values come from RimWorld record defs.
- `StatSource.CalculatedStat` – values computed by a provider class.

## Icons and Value Transformers

You can provide optional UI helpers:
- `icon`: explicit texture
- `iconSelectorType`: custom icon selector
- `valueTransformerType`: custom formatter (example: `TimeTicksValueTransformer`)

```csharp
StatRegistry.Register(
    "PAWN_TIME_FOO",
    StatCategory.TIME_ACTIVITY,
    source: StatSource.RecordDef,
    recordDefName: "TimeFoo",
    valueTransformerType: typeof(TimeTicksValueTransformer));
```

## Translations

For display strings, add keyed translations:

```xml
<RimMetrics.StatTypes.PAWN_MY_STAT>My stat label</RimMetrics.StatTypes.PAWN_MY_STAT>
<RimMetrics.StatTypes.PAWN_MY_STAT.Description>Optional description</RimMetrics.StatTypes.PAWN_MY_STAT.Description>
```

If the stat lives in a compat mod, place translations in that compat’s language folder so it only loads when the mod is active (via `LoadFolders.xml`).