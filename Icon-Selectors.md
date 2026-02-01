# Icon Selectors

Icon selectors control which icon is shown for a stat row in the UI. They are used by RimMetrics when rendering stat lists and grouped stats.

## Where They Are Used

The UI resolves an icon selector from a stat’s metadata (`StatMeta.IconSelectorType`). If no custom selector is supplied, RimMetrics uses:
- `DefIconSelector` for keyed stats
- `SimpleIconSelector` for non‑keyed stats

## How to Register an Icon Selector

When you register a stat, pass `iconSelectorType`:

```csharp
StatRegistry.Register(
    "PAWN_CRAFTS_BY_QUALITY",
    StatCategory.CRAFTING_PRODUCTION,
    hasKey: true,
    iconSelectorType: typeof(QualityIconSelector));
```

## Implementing a Selector

Create a class that inherits `StatIconSelector` and implement `TryGetIcon`.

```csharp
public sealed class MyIconSelector : StatIconSelector
{
    public override bool TryGetIcon(StatMeta meta, string key, out StatIconData iconData)
    {
        // build iconData here
        iconData = new StatIconData { Icon = /* Texture2D */ };
        return true;
    }
}
```

`StatIconData` supports multiple sources:
- Direct `Texture2D`
- Def icons (`UseDefIcon`, `Def`, `StuffDef`)

## Tips

- For keyed stats, use the key to select different icons per entry.
- Keep icon resolution fast; selectors are called frequently when rendering lists.
