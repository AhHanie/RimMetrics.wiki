# Calculated Stat Providers

Calculated stat providers compute derived stats rather than reading stored totals. They let you create stats based on existing data.

## Where They Are Used

Calculated stats are registered with `StatSource.CalculatedStat`. The `StatMeta.CalculatorType` identifies the provider class used to compute the value.

## How to Register a Calculated Stat

```csharp
StatRegistry.Register(
    "GAME_SHOTS_ACCURACY",
    StatCategory.COMBAT,
    source: StatSource.CalculatedStat,
    statValueType: StatValueType.Float,
    calculatorType: typeof(GameShotsAccuracyAverageStatProvider),
    autoRegisterGameStat: false);
```

## Implementing a Provider

Providers inherit `CalculatedStatProvider` and implement `CalculateInt` and/or `CalculateFloat`.

```csharp
public sealed class MyCalculatedStatProvider : CalculatedStatProvider
{
    public override int CalculateInt(string statId)
    {
        // game-level
        return 0;
    }

    public override int CalculateInt(string statId, Comp_PawnStats comp)
    {
        // pawn-level
        return 0;
    }

    public override float CalculateFloat(string statId)
    {
        return 0f;
    }

    public override float CalculateFloat(string statId, Comp_PawnStats comp)
    {
        return 0f;
    }
}
```

## Tips

- Use `CalculatedStatProviderCache` to reuse provider instances (RimMetrics already does this for you).
- Only use calculated stats when you cannot store a stat directly via increments.
- For derived stats, ensure the base stats exist and are tracked correctly.
