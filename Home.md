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

## Notes

- Most compat content should live under `source/Compat/<ModName>/`.
- Keep compat translations in their own load folder and wire them via `LoadFolders.xml`.
- Some settings require a game restart to take effect.