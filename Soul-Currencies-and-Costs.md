# Soul Currency

## What are they?
Soul Currencies are the resources used to level up attributes.
Inspired heavily by souls-like games (yes, Elden Ring included), they are primarily
earned through combat, but are not limited to it.  

Players can gain souls by:  
- Killing Mobs  
- Breaking blocks  
- Mining ores (higher rewards per hit, scaling with mining-related aspects)  

Souls are global currencies, meaning:  
- Multiple attributes can share the same currency  
- Attributes may require multiple currencies  
- You can define entirely custom progression systems 
 
# How Soul Cost Is Calculated
## Player Level
Player level is calculated as the sum of all attribute values, rounded down.  
`Player Level = floor(sum of all attribute values)`  
If a player has 13 attributes, each starting at 1.0:  
`
1 + 1 + 1 + ... (13 times) = 13
Player Level = 13
`
## Attribute Upgrade Cost Formula
Each soul currency defines how expensive leveling becomes as the player progresses.  
```Text
Level Padding = Level × 2

Multiplier = SoulCostMultiplier + (Level × 0.125) + (InitialSoulCost × 0.01)

Scaled Cost = (MinSoulCostPerLevel + Level Padding) × Multiplier

Final Cost = InitialSoulCost + Scaled Cost

Final Cost = min(Final Cost, MaxSoulCost)
```
### Example darkrpg.souls.json:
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
```Text
Level = 13

Level Padding = 13 × 2 = 26

Multiplier = 1.025 + (13 × 0.125) + (600 × 0.01) = 8.65

Scaled Cost = (15 + 26) × 8.65 = 354.65

Final Cost = 600 + 354.65 = 954.65
```
## Properties

### Soul ID
The unique identifier of the soul currency.  
Used internally by the engine and referenced by attributes.  

### Soul Name
The name of the currency itself, shown in the /drpgprofile GUI.

### Soul Description
The description of the currency, can put anything in here, show's up in /drpgprofile GUI.

### Starting Souls
If you so wish, players may start with x currency as they're created for the first time.

### Initial Soul Cost
The initial cost of the currency.

### Minimum Soul Cost Per Level
The lower bound of the soul cost that increases the cost per level.

### Max Soul Cost
The upper bound max of the cost, preventing extravagant amounts of  
currency needed to level after this.

### Soul Cost Multiplier
The cost multiplier for the currency.

### Example custom attribute tenebris.runes.json:
```json
{
  "soulID": "tenebris.runes",
  "soulName": "Runes",
  "soulDescription": "Elden ring much?",
  "startingSouls": 0.0,
  "initialSoulCost": 400.0,
  "minSoulCostPerLevel": 8.0,
  "maxSoulCost": 1000000.0,
  "soulCostMultiplier": 1.08
}
```