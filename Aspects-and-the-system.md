# Aspects

## What are they?
Aspects are the low-level stat modifiers used by Attributes and Status Effects.  
You can think of them as "stat operations" with a key + operation + value.

The key naming convention matters a lot because other systems reference it directly.

## Key format is strict
Use:

`darkrpg.<statname>.<identifier>`

Valid statname examples:
- `health`
- `stamina`
- `mana`
- `oxygen`
- `signature`
- `ammo`
- `damage`
- `defense`
- `flatdefense`
- `critchancemin`
- `critchancemax`
- `critdamage`
- `mining`
- `miningloot`
- `woodcutting`
- `healthregenPercent`
- `healthregenflat`
- `staminaregenPercent`
- `staminaregenflat`
- `manaregenPercent`
- `manaregenflat`
- `maxdurability`
- `mobloot`
- `farmingloot`
- `durabilityregen`

If you use non-stat prefixes, resolver routing can miss expected behavior.

## Current schema
Use this format:

### Example `darkrpg.health.1.json`
```json
{
  "tooltip": "aspect names are engine-specific. Try not to mess it up.",
  "aspectName": "darkrpg.health.1",
  "operationType": "ADD",
  "aspectPower": 1.0
}
```

## Properties
### `tooltip`
Purely informational.

### `aspectName`
The key of this aspect. Keep it in sync with the file name if possible.

### `operationType`
The operation to apply. Valid values:
- `ADD`
- `SUB`
- `MULTI`

### `aspectPower`
The amount used by the operation.

## Validation / fallback behavior
- Missing or bad fields are sanitized at load.
- If another system references an aspect key that does not exist, the manager auto-creates one.
- Auto-created aspects use:
  - `operationType = ADD`
  - `aspectPower = 0`
  - generated tooltip text

So the mod will not hard-crash from a missing aspect key.

## Preset-added aspects
Built-in preset identity packs now add extra aspects too, but they still follow the same strict format.

Examples:
- `darkrpg.damage.defaultprecision`
- `darkrpg.defense.hardshatteredguard`
- `darkrpg.health.easyblessedvitality`

### Example custom aspect `darkrpg.mining.2.json`
```json
{
  "tooltip": "Mining scaling tier 2",
  "aspectName": "darkrpg.mining.2",
  "operationType": "MULTI",
  "aspectPower": 0.0305
}
```
> Adds about +3.05 percent mining multiplier from that aspect tier.
