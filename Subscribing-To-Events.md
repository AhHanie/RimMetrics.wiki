# Subscribing to Stat Events

RimMetrics exposes a public event you can subscribe to for stat updates.

## API

```csharp
StatUpdateEvents.StatUpdated += OnStatUpdated;

private static void OnStatUpdated(StatUpdateEvent evt)
{
    // evt.Delta    => the increment applied (float)
    // evt.Record   => the StatRecord after the update
}
```

`StatUpdateEvent` fields:
- `Delta`: the increment applied (int and float increments are passed as float).
- `Record`: the updated `StatRecord` (contains `TypeId`, `Key`, `Category`, `StatType`, `Source`, totals, etc.).

## Common Uses

- Mirror stats into your own tracking system.
- Trigger achievements or unlocks.
- Aggregate or log stats externally.

## Notes

- Events fire for both pawn and game stats.
- Events fire for manual stat updates (increments and set updates).
- If you only care about specific stats, check `evt.Record.TypeId`.

Example filter:
```csharp
private static void OnStatUpdated(StatUpdateEvent evt)
{
    if (evt.Record == null)
    {
        return;
    }

    if (evt.Record.TypeId == "PAWN_KILLS")
    {
        // react to kills
    }
}
```
