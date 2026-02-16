# Mobs
In Hytale these are NPC entities, including hostile mobs.  
Darktidings scales them and also captures per-mob definitions.

## Core mob systems
### Scaling
Mob scaling uses:
- Distance/region difficulty
- Calculated mob level
- Config toggles for health/damage scaling
- Passive/neutral list checks

### Nameplate
Hostile mobs show:

`<Display Name> [SL <level>]`

Display name comes from per-mob definition first, then fallback from npc type/role.

### Rewards
Soul rewards are resolved from:
1. Per-mob definition rewards
2. Global mob scaling config rewards (fallback)

Extra item drops (bonus loot) are also implemented:
1. Death observer captures killer context.
2. Mob bridge flow reads `darkrpg.mobloot` (attribute + status modified).
3. Extra quantity/proc is rolled from the mob drop list and inserted into killer inventory.

So yes, mob bonus loot is live and not just a config placeholder.

## Hostile mob capture pipeline
Capture now comes from 3 paths:
1. AssetMap seed on server/world startup (`WorldNPCSpawn` + `BeaconNPCSpawn`)
2. Runtime NPC scan system (every tick interval)
3. Death fallback capture during mob death flow

Hostile filtering is done against neutral/passive list.

Passive defaults explicitly include:
- `lobster/lobsters`
- `bat/bats`
- `snail/snails`

Forced-hostile override:
- `toad/toads`

## Where mob definitions are saved
Current write path:

`MOB/MOBDATA/<mobTypeId>/MobDefinition.json`

Compatibility read path is still supported:

`MOBS/MOBDATAS/*`

When presets are applied, `MOB` and `MOBS` are replaced from preset files (not compounded/merged).

Normal runtime capture is incremental:
- only the touched mob definition is created/updated.

## Per-mob definition schema
### Example `MOB/MOBDATA/skeleton/MobDefinition.json`
```json
{
  "mobTypeId": "skeleton",
  "displayName": "Skeleton",
  "followsGlobal": true,
  "mobTypeVariant": { "key": "darkrpg.variant.normal" },
  "variationTagChances": {
    "darkrpg.variant.elite": { "isToggled": true, "value": 0.06 },
    "darkrpg.variant.boss": { "isToggled": true, "value": 0.01 }
  },
  "soulRewards": {
    "darkrpg.souls": {
      "baseReward": 75.0,
      "levelScaling": {
        "isToggled": true,
        "everyX": 1.0,
        "valuePerX": 3.0
      },
      "healthScaling": {
        "isToggled": true,
        "everyX": 8.5,
        "valuePerX": 4.5
      },
      "damageScaling": {
        "isToggled": true,
        "everyX": 0.75,
        "valuePerX": 2.75
      }
    }
  }
}
```

## Mob variations mini-system
Variation definitions are under:

`MOB/MOBVARIATIONS/*.json`

Default variation ids:
- `darkrpg.variant.normal`
- `darkrpg.variant.elite`
- `darkrpg.variant.boss`

Base variant forcing by mob type id:
- contains `elite` => elite
- contains `boss` or `golem` => boss
- otherwise normal

## Global mob config
Global settings are in:

`MOBS/MobScalingConfig.json`

This includes:
- Damage scaling toggles
- Health scaling toggles
- Health padding step scales
- Default soul reward scales

## Notes
- If a mob definition has no reward map, defaults are injected.
- If display name is missing, it is generated from mob type id.
- Passive mobs are skipped from hostile capture.
- `followsGlobal=true` means per-mob overrides are ignored and global mob config is used.
