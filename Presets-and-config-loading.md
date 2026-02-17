# Presets and config loading

## What a preset is
A preset is a full game-style profile for your world or server.

Preset files live here:

`PRESETS/<PresetFolderName>/...`

When you apply one, Darktidings reads directly from that folder.

## Important behavior: preset apply is replace, not merge
Applying a preset does this:
1. Clears the active managed config folders.
2. Copies managed folders from the selected preset.
3. Reloads all definitions.

In plain words: applying a preset fully swaps your active setup to that preset profile.

## Managed folders
These are replaced when you apply a preset:
- `ASPECTS`
- `SOULS`
- `ATTRIBUTES`
- `STAT_EFFECTS`
- `ENCHANTMENTS`
- `MOBS`
- `MOB`

`MOB` includes both mob data and mob variation data.

## Built-in presets at a glance
You can apply these out of the box:
- `EasyDefault`
- `Default`
- `HardDefault`
- `MMOStyle`
- `EldenRing`

Quick guide:
- `EasyDefault`: forgiving and faster progression, great for casual play.
- `Default`: balanced baseline, best starting point for most servers.
- `HardDefault`: tougher fights and stricter progression.
- `MMOStyle`: long-session grind feel, strong for party/raid style play.
- `EldenRing`: high-risk, high-pressure souls-like pacing.

## Built-in preset breakdown (human-readable)

### EasyDefault
- Overall feel: relaxed and forgiving.
- Progression: fast soul gain and lighter pressure from enemies.
- Combat style: sustain-focused with softer punishment.
- Soul currency name: `Soul Fragments`.
- Enchanting economy: lower of the built-in profiles (around 520+ base ranges).
- Good fit for: casual servers, newer players, chill co-op runs.

### Default
- Overall feel: fair and balanced.
- Progression: steady pace without major spikes in difficulty.
- Combat style: moderate offense and defense with reliable baseline tuning.
- Soul currency name: `Soul Fragments`.
- Enchanting economy: mid-low built-in baseline (around 560+ base ranges).
- Good fit for: first-time setup, mixed-skill groups, general-purpose survival.

### HardDefault
- Overall feel: demanding but still readable.
- Progression: slower economy and tighter resource pressure.
- Combat style: stronger enemy threat with punishing armor break tools.
- Soul currency name: `Soul Fragments`.
- Enchanting economy: noticeably pricier (around 650+ base ranges).
- Good fit for: experienced players who want challenge without full souls-like intensity.

### MMOStyle
- Overall feel: campaign and raid oriented.
- Progression: long-haul grind pacing with stronger late-fight scaling.
- Combat style: sustained pressure, group-friendly buffs, and structured debuffs.
- Soul currency name: `Heroism`.
- Enchanting economy: high-tier costs (around 780+ base ranges).
- Good fit for: community servers, group progression, long seasonal worlds.

### EldenRing
- Overall feel: brutal, high-stakes souls-like profile.
- Progression: scarce currency, expensive upgrades, and heavy risk/reward.
- Combat style: very punishing fights with high-impact offense and vulnerability windows.
- Soul currency name: `Runes`.
- Enchanting economy: highest built-in costs (around 900+ base ranges).
- Good fit for: hardcore players and servers built around difficult combat mastery.

## Auto example preset
If missing, Darktidings auto-generates:

`PRESETS/ExampleFilePreset`

It includes:
- the full managed folder structure
- editable snapshot files
- a short README with copy/apply steps

## Create your own preset
1. Copy `PRESETS/ExampleFilePreset` into a new folder name, for example `PRESETS/MyServerPreset`.
2. Edit the JSON files in that folder.
3. Apply it with:

`/DRPGAdmin applypreset MyServerPreset`

## Commands
- `/DRPGAdmin listpresets`
- `/DRPGAdmin applypreset <preset>`
- `/DRPGAdmin reloaddefs`

## Notes
- If some files are missing in your preset folder, defaults may regenerate on reload.
- Aspect keys still need the normal format: `darkrpg.<statname>.<identifier>`.
