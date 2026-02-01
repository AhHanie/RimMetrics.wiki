# Value Transformers

Value transformers control how stat values are displayed in the UI. They don’t change the stored value—only the rendered text.

## Where They Are Used

`StatValueTransformerResolver` is called by UI panels like `StatsListPanel` and `TopStatsPanel`. If a stat has a `ValueTransformerType`, the transformer can replace the formatted string.

## How to Register

Pass `valueTransformerType` when registering a stat:

```csharp
StatRegistry.Register(
    "PAWN_TIME_AS_COLONIST_OR_COLONY_ANIMAL",
    StatCategory.TIME_ACTIVITY,
    source: StatSource.RecordDef,
    recordDefName: "TimeAsColonistOrColonyAnimal",
    valueTransformerType: typeof(TimeTicksValueTransformer));
```

## Implementing a Transformer

```csharp
public sealed class MyValueTransformer : StatValueTransformer
{
    public override bool TryTransformToString(
        StatMeta meta,
        string key,
        StatValueType valueType,
        int intValue,
        float floatValue,
        out string value)
    {
        // return true if you set a custom string
        value = "custom";
        return true;
    }
}
```

## Tips

- Return `false` to fall back to the default formatter.
- Use transformers for time, rates, percentages, or compact display formats.
