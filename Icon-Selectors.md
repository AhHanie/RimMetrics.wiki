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
public class MyIconSelector : StatIconSelector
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

## Example: Def-Based Icon (Keyed Stat)

Use the key to resolve a RimWorld `Def` and show its icon.

```csharp
public class ThingDefIconSelector : StatIconSelector
{
    public override bool TryGetIcon(StatMeta meta, string key, out StatIconData iconData)
    {
        iconData = null;
        if (string.IsNullOrWhiteSpace(key))
        {
            return false;
        }

        var def = DefDatabase<ThingDef>.GetNamedSilentFail(key);
        if (def == null)
        {
            return false;
        }

        iconData = new StatIconData
        {
            UseDefIcon = true,
            Def = def
        };
        return true;
    }
}
```

Registration:
```csharp
StatRegistry.Register(
    "PAWN_WEAPONS_EQUIPPED",
    StatCategory.EQUIPMENT,
    hasKey: true,
    iconSelectorType: typeof(ThingDefIconSelector));
```

## Example: Texture Icon (Non‑Keyed)

```csharp
public class SimpleTextureSelector : StatIconSelector
{
    private static readonly Texture2D Icon = ContentFinder<Texture2D>.Get("UI/MyIcon");

    public override bool TryGetIcon(StatMeta meta, string key, out StatIconData iconData)
    {
        iconData = new StatIconData { Icon = Icon };
        return true;
    }
}
```

## Example: Quality‑Based Keyed Icon

If your keys are quality strings (`Awful`, `Normal`, `Legendary`, etc.), you can map them to quality icons.

```csharp
public class QualityKeyIconSelector : StatIconSelector
{
    public override bool TryGetIcon(StatMeta meta, string key, out StatIconData iconData)
    {
        iconData = null;
        if (!Enum.TryParse(key, out QualityCategory quality))
        {
            return false;
        }

        iconData = new StatIconData
        {
            UseDefIcon = true,
            Def = ThingDefOf.Silver,
            Quality = quality
        };
        return true;
    }
}
```
