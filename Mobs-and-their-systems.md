# Mobs
More precisely called NPCs in Hytale (Yes even the skeletons are.)  
These creatures range from critters to big baddies. And with it,  
our mod handles mob scaling. It may or may not conflict with other mob  
scaling mods (most likely additive).  

Biome level is computed first, then mob max health by a random multiple  
in addition to the average level of all players existing by a random multiple as well.

## The scaling
Mobs scale, yes they do. What do they scale with?  
Player scaling:  
- Mobs scale with the player. Mostly Average level.
- Only health scales with player level.

Biome (or to be fair distance) scaling:  
Mobs scale by distance (TO-DO: actual biome scaling) from X:0,Z:0.  
- Damage and Health.

NPC / Entity Level"  
Of course they also scale by their own level.
- Damage and Health scales.  

Mob scaling is mostly additive, everything in the config ascertains to that.  
Finally, soon I'll make the distances itself configurable.

## How Mob Region scaling works
1. World Regions  
The world is divided into square regions.
`REGION_SIZE = 256`  
Each entity belongs to a region based on its X and Z position.  
` Region X = floor(X / 256) & Region Z = floor(Z / 256) `  

2. Distance from Origin  
Difficulty is based on Manhattan distance from the origin.  
` Distance From Origin = |Region X| + |Region Z| `  

This means:  
- Moving north, south, east, or west increases difficulty
- Diagonal movement increases difficulty faster
- Negative coordinates are handled correctly

3. Raw Level Calculation  
Each region adds a fixed amount of levels.  
`BASE_LEVEL = 5`  
`LEVELS_PER_REGION 2`  
`Raw Level = Base Level + (Distance From Origin × Levels Per Region)`  

### Example Mob Level
```text
Region X = floor(640 / 256) = 2
Region Z = floor(-256 / 256) = -1

Distance From Origin = |2| + |-1| = 3

Raw Level = 5 + (3 × 2) = 11
```
## MobscalingConfig.json
```json
{
  "biomeDamageScaling": {
    "isToggled": true,
    "value": 0.24
  },
  "levelDamageScaling": {
    "isToggled": true,
    "value": 0.175
  },
  "avgLevelHealthScaling": {
    "isToggled": true,
    "value": 0.5
  },
  "biomeHealthScaling": {
    "isToggled": true,
    "value": 1.25
  },
  "mobLevelScalingHealth": {
    "isToggled": true,
    "value": 1.0
  },
  "healthLevelPadding": {
    "isToggled": true,
    "everyX": 15.0,
    "valuePerX": 5.0
  },
  "averagedLevelHealthPadding": {
    "isToggled": true,
    "everyX": 50.0,
    "valuePerX": 30.0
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
## Properties  
### Damage scaling  
Controls mob damage scaling. Can be disabled / enabled.  
- Biome Damage Scaling  
- - Does the mob deal bonus damage? By how much per biome level?  
- Level Damage Scaling  
- - Does the mob deal bonus damage? By how much per mob level?  
### Health scaling  
- Avg Level Health Scaling  
- - Determines how much scaling this gives per existing player and their levels.  
- Biome Health Scaling  
- - Does the mob get bonus health? By how much per biome level?  
- Mob Level Scaling Health (I know, inconsistent.)  
- - Does the mob get bonus health? By how much per mob level?  
- Health level Padding  
- - How much health does this mob get per X set of MOB LEVELS.  
- Averaged Level Health Padding  
- - How much health does this mob get per x set of AVERAGE PLAYER LEVELS.  

### Currency rewards  
Soul rewards give the player souls as the mob gets defeated.  
You can add your own currencies if you defined them in [Soul Currencies and Costs.](https://github.com/Zachary1428/Darktidings-Documentation/wiki/Soul-Currencies-and-Costs)  

### Custom reward:
```json
 "soulRewards": {
    "tenebris.runes": {
      "baseReward": 0.0,
      "levelScaling": {
        "isToggled": true,
        "everyX": 1.0,
        "valuePerX": 10.0
      },
      "healthScaling": {
        "isToggled": true,
        "everyX": 1,
        "valuePerX": 10
      },
      "damageScaling": {
        "isToggled": true,
        "everyX": 0.1,
        "valuePerX": 1
      }
    }
  }
```  
> roughly gives a lot per kill. Effectively: base + (level * 10) + (max health * 10) + ((bonus damage * 0.1) * 1)