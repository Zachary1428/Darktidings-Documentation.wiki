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

## Hostile mob capture pipeline
Capture now comes from 3 paths:
1. AssetMap seed on server/world startup (`WorldNPCSpawn` + `BeaconNPCSpawn`)
2. Runtime NPC scan system (every tick interval)
3. Death fallback capture during mob death flow

Hostile filtering is done against neutral/passive list.

## Where mob definitions are saved
Current write path:

`MOB/MOBDATA/<mobTypeId>/MobDefinition.json`

Compatibility read path is still supported:

`MOBS/MOBDATAS/*`

When presets are applied, `MOB` and `MOBS` are replaced from preset files (not compounded/merged).

## Per-mob definition schema
### Example `MOB/MOBDATA/skeleton/MobDefinition.json`
```json
{
  "mobTypeId": "skeleton",
  "displayName": "Skeleton",
  "followsGlobal": true,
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
