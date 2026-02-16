# Soul Currency

## What are they?
Soul currencies are the resources used by progression systems.

Right now they are used by:
- Attribute upgrades
- Enchantment upgrades
- Mob rewards

## How player level is computed
Player level is the floor of total attribute values:

`Player Level = floor(sum of all attribute values)`

## Attribute upgrade cost formula
This is the current formula used for attribute soul cost (`DRPGSoulCalculator`):

```text
LevelPadding = Level * 2

Multiplier = SoulCostMultiplier + (Level * 0.125) + (InitialSoulCost * 0.01)

ScaledCost = (MinSoulCostPerLevel + LevelPadding) * Multiplier

FinalCost = InitialSoulCost + ScaledCost

FinalCost = min(FinalCost, MaxSoulCost)
```

Then value is floored to 2 decimals.

### Example `darkrpg.souls.json`
```json
{
  "soulID": "darkrpg.souls",
  "soulName": "Soul Fragments",
  "soulDescription": "Used to increase attributes.",
  "startingSouls": 0.0,
  "initialSoulCost": 600.0,
  "minSoulCostPerLevel": 15.0,
  "maxSoulCost": 1000000.0,
  "soulCostMultiplier": 1.025
}
```

## Enchantment upgrade cost (different system)
Enchantments do not use the attribute formula.  
They use per-enchantment config values (`minmaxCost`, `costPerLevel`, `costMultiplier`).

See: [Enchantments and the system](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Enchantments-and-the-system)

Built-in presets also enforce higher enchant cost floors (500+ base ranges, preset dependent).

## Properties
### `soulID`
Unique id for this currency.

### `soulName`
Display name in UI.

### `soulDescription`
Description text.

### `startingSouls`
Initial amount for new players.

### `initialSoulCost`
Base upgrade cost component.

### `minSoulCostPerLevel`
Added to level scaling term.

### `maxSoulCost`
Hard cap for computed cost.

### `soulCostMultiplier`
Multiplier term used in cost formula.

### Example custom currency `tenebris.runes.json`
```json
{
  "soulID": "tenebris.runes",
  "soulName": "Runes",
  "soulDescription": "Another progression currency",
  "startingSouls": 0.0,
  "initialSoulCost": 400.0,
  "minSoulCostPerLevel": 8.0,
  "maxSoulCost": 1000000.0,
  "soulCostMultiplier": 1.08
}
```
