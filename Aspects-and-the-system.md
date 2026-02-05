#Aspects

## What are they?
Aspects are the core identity of an attribute. It is the binding stat that attributes use in order  
to improve a stat. Aspects are engine specific so it's imperative that the naming is preserved and  
are indexed with an identifier ".1" ".2" ".3" etc. Why? Because it keeps coherence for the mod  
to utilize and bind with both Hytale's system and the mod's own systems.

### Example darkrpg.health.1.json:
```json
{
  "tooltip": "aspect names are engine-specific. Try not to mess it up.",
  "aspectName": "darkrpg.health.1",
  "aspectType": "ADD",
  "aspectPower": 1.0
}
```
## Properties
### Tooltip:
Does nothing. Just a reminder from me to you.
### Aspect Name:
Key name, both the file and this must be the same. the ".1" is the index.  
The key name for each stat us right after the "darkrpg.", to which  
each key name modifies that specific stat. Ex: "health", "stamina", etc.
### Aspect Type:
The operation. It can be ADD / MULTI / SUB.
### Aspect Power:
The amount the aspect gives / multiplies / subtracts.

### Example custom aspect darkrpg.mining.2.json:
```json
{
  "tooltip": "aspect names are engine-specific. Try not to mess it up.",
  "aspectName": "darkrpg.mining.2",
  "aspectType": "MULTI",
  "aspectPower": 0.0305
}
```
> Increases mining damage percentage by +0.305%
