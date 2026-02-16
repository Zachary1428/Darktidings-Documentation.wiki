# Attributes

## What are they?
Attributes are player progression stats.  
Each attribute points to one or more Aspects, and leveling that attribute applies those aspect effects.

Attributes also define which soul currencies are spent when leveling them.

### Example `darkrpg.vigor.json`
```json
{
  "attributeID": {
    "key": "darkrpg.vigor"
  },
  "attributeName": "Vigor",
  "attributeDescription": "Vigor greatly increases health, slightly in defenses and stamina",
  "startValue": 1.0,
  "minValue": 1.0,
  "maxValue": 1000.0,
  "aspects": [
    { "key": "darkrpg.health.3" },
    { "key": "darkrpg.defense.1" },
    { "key": "darkrpg.flatdefense.1" },
    { "key": "darkrpg.stamina.1" }
  ],
  "soulCurrency": [
    { "key": "darkrpg.souls" }
  ]
}
```

## Properties
### `attributeID`
Unique id key for the attribute.

### `attributeName`
Shown in UI.

### `attributeDescription`
Shown in UI.

### `startValue`
Initial value when player data is created.

### `minValue` / `maxValue`
Hard bounds for this attribute.

### `aspects`
List of aspect keys this attribute applies per level.

### `soulCurrency`
Currencies required to level this attribute.

## Validation / fallback behavior
- If an attribute file is missing/invalid, the loader normalizes values.
- If referenced aspects are missing, they are auto-created.
- If `soulCurrency` is missing/invalid, fallback is `darkrpg.souls`.
- If an attribute key is referenced but does not exist, a generated default is created.

## Preset interaction
Built-in presets can rebalance attribute caps and soul currency usage globally.

Examples:
- Easier presets can allow higher caps and lighter scaling.
- Harder presets can clamp toward tighter caps with stricter economy.

After applying a preset, attributes are reloaded from the selected preset folder data.

## Attribute soul costs in UI
Main screen shows costs per currency for:
- `+1`
- `+5`

Those come from each soul currency's current dynamic soul cost at the player's current total level.

## Bonus loot related keys (implemented)
These are actively consumed by runtime systems right now:

- `darkrpg.miningloot`: bonus mining drop proc/quantity behavior
- `darkrpg.farmingloot`: farming yield multiplier
- `darkrpg.farmseedchance`: chance to preserve/guarantee seed on mature crop harvest
- `darkrpg.mobloot`: extra loot on hostile mob kills

Runtime hooks:
- Block/farming: `HytaleCaptureBlockDamage`
- Mob kills: `BridgeMobManager.applyMobLootBonus(...)`

### Example custom attribute `tenebris.megahealth.json`
```json
{
  "attributeID": { "key": "tenebris.megahealth" },
  "attributeName": "Mega Health",
  "attributeDescription": "Gives a lot of health and some defenses",
  "startValue": 1.0,
  "minValue": 1.0,
  "maxValue": 9999.0,
  "aspects": [
    { "key": "darkrpg.health.1" },
    { "key": "darkrpg.health.2" },
    { "key": "darkrpg.health.3" },
    { "key": "darkrpg.defense.3" },
    { "key": "darkrpg.flatdefense.3" }
  ],
  "soulCurrency": [
    { "key": "darkrpg.souls" }
  ]
}
```
