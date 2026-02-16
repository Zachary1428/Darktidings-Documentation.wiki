# Presets and config loading

## Preset model
Presets are file-oriented and folder-driven.

Source path:

`PRESETS/<PresetFolderName>/...`

When you apply a preset, the mod reads from that folder structure directly.

## Managed folders
These folders are managed by preset apply:
- `ASPECTS`
- `SOULS`
- `ATTRIBUTES`
- `STAT_EFFECTS`
- `ENCHANTMENTS`
- `MOBS`
- `MOB`

Note:
- `MOB/MOBDATA` and `MOB/MOBVARIATIONS` are both included because `MOB` is managed as a whole.

## Replace behavior (important)
Applying a preset does a replace pass:
1. Clears active managed folders in current mod data.
2. Copies managed folders from selected preset.
3. Reloads backend definitions in normal load order.

This is not merge/compound behavior.

## Built-in presets
Built-ins can be applied by name/alias and are materialized to folders as needed.

Built-in folder names:
- `EasyDefault`
- `Default`
- `HardDefault`
- `MMOStyle`
- `EldenRing`

## Auto example preset
An example file preset is auto-generated when missing:

`PRESETS/ExampleFilePreset`

It includes:
- full managed folder structure
- snapshot files you can edit
- README guidance

## Create your own preset
1. Copy `PRESETS/ExampleFilePreset` to a new folder name, for example `PRESETS/MyServerPreset`.
2. Edit JSON files inside your copied folder.
3. Apply with:

`/DRPGAdmin applypreset MyServerPreset`

## Commands
- `/DRPGAdmin listpresets`
- `/DRPGAdmin applypreset <preset>`
- `/DRPGAdmin reloaddefs`

## Notes
- If a preset folder is missing some managed folders/files, defaults can regenerate for missing definitions during reload.
- Aspect keys must still follow strict naming (`darkrpg.<statname>.<identifier>`), even inside preset folders.
