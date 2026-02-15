# Enchantments

## What are they?
Enchantments are item-driven effects that map into Status Effects.

They are:
- Stored on item metadata
- Synced from player inventory to runtime component
- Converted to status effects each tick

Some effects target self, others target enemy on hit.

## Definition schema
### Example `darkrpg.enchantment.VitalityWard.json`
```json
{
  "enchantmentKey": { "key": "darkrpg.enchantment.VitalityWard" },
  "displayName": "Vitality Ward",
  "description": "Perhaps the Erdtree gives you vitality",
  "minmaxLevel": {
    "isToggled": true,
    "minVal": 1.0,
    "maxVal": 10.0
  },
  "minmaxCost": {
    "isToggled": true,
    "minVal": 14.0,
    "maxVal": 900.0
  },
  "costPerLevel": {
    "isToggled": true,
    "everyX": 1.0,
    "valuePerX": 10.0
  },
  "costMultiplier": {
    "isToggled": true,
    "value": 1.12
  },
  "soulCurrency": [
    { "key": "darkrpg.souls" }
  ],
  "statusEffects": [
    {
      "key": { "key": "darkrpg.status.VitalityBuff" },
      "targetSelf": true
    }
  ]
}
```

## Enchantment cost formula
Current upgrade cost formula (`EnchantmentUpgradeService`):

```text
Raw = minCost

if costPerLevel.isToggled:
  Raw += floor(currentLevel / everyX) * valuePerX

if costMultiplier.isToggled and multiplier > 0:
  Raw *= multiplier

if minmaxCost.isToggled:
  Raw = clamp(Raw, minCost, maxCost)

Cost = floor(Raw * 100) / 100
```

Important:
- This is different from attribute soul cost formula.
- If an enchantment lists multiple soul currencies, each listed currency pays this computed cost.

## Runtime flow
1. Item metadata enchantments are read from held/active/utility/tools/armor.
2. Runtime enchant component is synced.
3. Enchantment effects map into status runtimes.
4. Status system applies final stat/effect behavior.

## Enchantment table UI
UI shows:
- Current level and next level
- Cost per soul currency for that enchantment
- Status effects that enchantment applies

Upgrade button checks max level + affordability before spending.

## Admin commands
- `/DRPGAdmin applyheldenchant <player> <enchantment> <power>`
- `/DRPGAdmin removeheldenchant <player> <enchantment>`
