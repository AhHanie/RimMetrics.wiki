# Creating a ModCompat Class

This page explains how to add a compatibility module so RimMetrics can register extra stats (and patches) only when another mod is active.

## What is ModCompat?

`ModCompat` is a simple base class that RimMetrics uses during startup. Each compat module:
- Declares whether it is enabled (`IsEnabled`).
- Returns the target mod’s package ID (`GetModPackageIdentifier`).
- Registers stats, patches, and any setup (`Init`).

RimMetrics scans all `ModCompat` subclasses at startup and initializes those that are enabled. It also records the mod name for the settings UI.

## Basic Template

```csharp
using Verse;

namespace RimMetrics
{
    public sealed class MyModCompat : ModCompat
    {
        public override bool IsEnabled()
        {
            return ModsConfig.IsActive("author.modid");
        }

        public override string GetModPackageIdentifier()
        {
            return "author.modid";
        }

        public override void Init()
        {
            if (!IsEnabled())
            {
                return;
            }

            // Register your stats here
            StatRegistry.Register("PAWN_MY_STAT", StatCategory.MISC_EVENTS);
        }
    }
}
```

## Where to Put the File

Add the file under `source/Compat/<YourModName>/` and ensure the `.csproj` includes it.

Example:
- `source/Compat/Infusion2/Infusion2Compat.cs`

## Optional: Harmony Patches

If you need to hook other mod behavior, create a separate patch class (keep compat logic isolated from base mod patches). Use a `Prepare()` method so the patch only runs when the target mod is active.

```csharp
[HarmonyPatch(typeof(SomeType), "SomeMethod")]
public static class MyCompatPatch
{
    public static bool Prepare()
    {
        return ModsConfig.IsActive("author.modid");
    }

    public static void Postfix()
    {
        // record stats
    }
}
```

## Translations & LoadFolders

If the compat adds new stat labels, put the translations in a compat-only folder and load it with `LoadFolders.xml`:

```
1.6/<CompatName>/Languages/English/Keyed/your_file.xml
```

```xml
<li IfModActive="author.modid">1.6/<CompatName></li>
```

This keeps compat translations from loading unless the mod is active.

## Summary

1) Create a `ModCompat` class.
2) Register stats in `Init()`.
3) Add optional patches with `Prepare()`.
4) Add translations in a compat folder.
5) Update `LoadFolders.xml` if you add assets.
