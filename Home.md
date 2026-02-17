# Welcome to the Darktidings Documentation wiki!
- Here you will find the current templates and examples for Aspects, Attributes, Souls, Status Effects, Enchantments, and Mob data.
- This is written to match what the mod is doing right now, not old schema.

# Quick start folder directories
## For client / players
1. Head to `%appdata%` and open `Hytale`.
2. Go to `UserData/Mods`.
3. Drop the mod in there.
4. Launch your save once with the mod enabled.
5. Go back to your Hytale folder and open `Saves/<SaveName>/mods`.
6. You should now see the generated Darktidings data folder.

## For server owners
1. Open your server folder.
2. Put the mod in your server `mods` folder.
3. Start the server once.
4. The mod will generate all needed definition folders/files.

# System load order (important)
1. Aspects
2. Souls
3. Attributes
4. Status Effects
5. Enchantments
6. Resolver

If your definitions look off after edits, use:

`/DRPGAdmin reloaddefs`

That reloads all definition files and prints a summary.

If you use `org.herolias.DynamicTooltipsLib` (dot format) in manifest deps, Hytale will throw codec decode errors and politely ruin your day.
Use `org.herolias:DynamicTooltipsLib` (`<group>:<name>` format) instead.

# Verified bonus loot status
Yes, these are implemented in runtime right now:
- Bonus block drops (mining context)
- Bonus farming yield + seed preservation/guarantee logic
- Bonus mob kill drops

Code hooks:
- Block/farming: `HytaleCaptureBlockDamage`
- Mob kills: `HytaleDeathObserverSystem -> BridgeMobManager.applyMobLootBonus(...)`

Also yes: default/fallback enchant cost baselines are now 550+ (so we are safely above 500).

# Presets (file-oriented)
Preset source-of-truth is folder based:

`PRESETS/<PresetFolderName>/...`

You can duplicate a preset folder, edit JSON files, and apply it directly.

Important behavior:
- Applying a preset replaces active managed folders (not merged/compounded).
- Managed folders are:
  - `ASPECTS`
  - `SOULS`
  - `ATTRIBUTES`
  - `STAT_EFFECTS`
  - `ENCHANTMENTS`
  - `MOBS`
  - `MOB`

Built-ins can still be applied by key/name, but the folder pipeline is what gets loaded.

Auto example:
- `PRESETS/ExampleFilePreset` is generated automatically if missing.

# Naming conventions (codebase)
- Bridge runtime classes use `Bridge*` naming (`ABridge*` / `IBridge*` for abstract/interface forms).
- Backend runtime classes use `DRPG*` naming (`ADRPG*` / `IDRPG*` for abstract/interface forms).
- Hytale-side package names remain as-is.

# Mob data behavior (important)
- Runtime hostile capture updates only the matching mob file (`MOB/MOBDATA/<id>/MobDefinition.json`).
- Reload clears in-memory mob data, then loads from disk.
- Preset apply is full replace for managed folders.

# Wiki pages
- [Aspects and the system](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Aspects-and-the-system)
- [Attributes and the system](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Attributes-and-the-system)
- [Soul Currencies and Costs](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Soul-Currencies-and-Costs)
- [Status Effects and the system](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Status-Effects-and-the-system)
- [Enchantments and the system](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Enchantments-and-the-system)
- [Mobs and their systems](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Mobs-and-their-systems)
- [Presets and config loading](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Presets-and-config-loading)
- [Tooltips and UI flow](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Tooltips-and-UI-flow)
- [Developer Integration API](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Developer-Integration-API)

# Admin commands
- `/DRPGAdmin reloaddefs`
- `/DRPGAdmin applypreset <preset>`
- `/DRPGAdmin listpresets`
- `/DRPGAdmin applystatuseffect <player> <effect> <power>`
- `/DRPGAdmin applyheldenchant <player> <enchantment> <power>`
- `/DRPGAdmin removeheldenchant <player> <enchantment>`
- `/DRPGTooltip` (opens custom item tooltip page)
- `/DRPGAdmin currency <player> <soulkey> <amount>` (set)
- `/DRPGAdmin addcurrency <player> <soulkey> <amount>`
- `/DRPGAdmin removecurrency <player> <soulkey> <amount>`
- `/DRPGAdmin attribute <player> <attribute> <amount>` (set)
- `/DRPGAdmin addattribute <player> <attribute> <amount>`
- `/DRPGAdmin removeattribute <player> <attribute> <amount>`

