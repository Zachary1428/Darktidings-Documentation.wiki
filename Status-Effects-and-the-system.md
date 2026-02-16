# Status Effects

## What are they?
Status Effects are runtime effects that can:
- Apply aspect-driven stat changes
- Apply direct attribute operations
- Tick over time
- Expire by duration

They can be applied by admin command and by enchantments.

Built-in presets now also inject themed status effects (identity packs), on top of defaults.

## Definition schema
### Example `darkrpg.status.VitalityBuff.json`
```json
{
  "statusKey": { "key": "darkrpg.status.VitalityBuff" },
  "statusName": "Vitality",
  "statusDescription": "Increases maximum health.",
  "buildUp": {
    "isToggled": false,
    "maxValue": 0.0
  },
  "effectOverTime": {
    "isToggled": true,
    "everyXSec": -1.0,
    "duration": 0.1
  },
  "attributeAffectors": {
    "isToggled": false,
    "effectList": []
  },
  "aspectEffectors": {
    "isToggled": true,
    "effectList": [
      {
        "aspectKey": { "key": "darkrpg.health.2" }
      }
    ]
  }
}
```

## Properties
### `statusKey`
Unique status id.

### `statusName`
Display name.

### `statusDescription`
Description text.

### `buildUp`
Optional buildup model (`isToggled`, `maxValue`).

### `effectOverTime`
Tick/time behavior (`isToggled`, `everyXSec`, `duration`).

### `attributeAffectors`
List of attribute operations:
- `attributeKey`
- `operand` (`ADD` / `SUB` / `MULTI`)
- `value`

### `aspectEffectors`
List of aspect keys to apply through status.

## Validation / fallback behavior
- Missing status keys are auto-generated.
- Missing aspect/attribute keys referenced in a status are auto-created in their own managers.
- Missing or invalid sections are sanitized to safe defaults (usually toggled false / empty list).

## Runtime flow
1. System ensures status component exists on entities.
2. Applies status stat deltas.
3. Ticks and expires effects.
4. Applies status-based attribute changes on player entities.

## Preset identity status effects
Each built-in preset adds themed status definitions to reflect that profile.

Examples:
- Easy: sustain/comfort effects
- Default: balanced guard/sunder effects
- Hard: pressure/armor-break effects
- MMOStyle: raid focus and raid debuff effects
- Elden Ring: high-risk offense and severe vulnerability effects

## Admin command
Apply a status to a player:

`/DRPGAdmin applystatuseffect <player> <effect> <power>`
