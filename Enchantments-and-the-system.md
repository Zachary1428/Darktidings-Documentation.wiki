# Enchantments

## What are they?
Enchantments are item-driven effects that map into Status Effects.

They are:
- Stored on item metadata
- Synced from player inventory to runtime component
- Converted to status effects each tick

Some effects target self, others target enemy on hit.

Built-in presets now add themed enchantments (identity packs) in addition to defaults.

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
    "minVal": 580.0,
    "maxVal": 1900.0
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
Current upgrade cost formula (`BridgeEnchantmentUpgradeService`):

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

## Preset cost floors
When a built-in preset identity pack is applied, enchantment definitions are normalized with higher base ranges.

Current preset floors (minimum base range target):
- Easy Default: 520+
- Default: 560+
- Hard Default: 650+
- MMOStyle: 780+
- Elden Ring: 900+

This keeps enchant progression meaningful and fair relative to each preset profile.

Base/default fallback behavior is also clamped higher now:
- Generated/missing-cost enchant definitions default to 550+ minimum range.

## Runtime flow
1. Item metadata enchantments are read from held/active/utility/tools/armor.
2. Runtime enchant component is synced.
3. Enchantment effects map into status runtimes.
4. Status system applies final stat/effect behavior.

## Native tooltip integration (inventory hover)
Enchantments now integrate with DynamicTooltipsLib so players see enchant lines in native inventory hover tooltips.

Current provider:
- id: `darktide:enchantments`
- source metadata: `darkrpg.enchantments`
- output lines:
  - `Enchantments:`
  - `- <Display Name> Lv.<Power>`

This provider is optional-runtime:
- If DynamicTooltipsLib is installed and enabled, it registers automatically.
- If not present, enchantments still function normally (you just lose the native hover lines).

Manifest key reminder:
- use `org.herolias:DynamicTooltipsLib`
- do not use dotted `org.herolias.DynamicTooltipsLib`

## Enchantment table UI
UI shows:
- Current level and next level
- Cost per soul currency for that enchantment
- Status effects that enchantment applies

Upgrade button checks max level + affordability before spending.

## Preset identity enchantments
Each built-in preset adds themed enchantments (examples):
- Easy: forgiving sustain/opening tools
- Default: balanced general-use and armor-break tools
- Hard: stronger pressure with higher costs
- MMOStyle: raid-oriented support/debuff tools
- Elden Ring: high-impact expensive souls-like tools

## Admin commands
- `/DRPGAdmin applyheldenchant <player> <enchantment> <power>`
- `/DRPGAdmin removeheldenchant <player> <enchantment>`
