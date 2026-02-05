#Attributes

## What are they?
Attributes are what you'd expect them to be. They apply any given aspect  
to your character as you increase them. Each attribute may contain any amount  
of aspects. You could even do a crazy attribute that applies like 10 different  
health aspects and it'll all compound with each other increasing your health  
exponentially.

### Example darkrpg.vigor.json:
```json
{
  "attributeID": "darkrpg.vigor",
  "attributeName": "Vigor",
  "attributeDescription": "Vigor greatly increases health, slightly in defenses and stamina",
  "startValue": 1.0,
  "minValue": 1.0,
  "maxValue": 1000.0,
  "aspects": [
    {
      "key": "darkrpg.health.3"
    },
    {
      "key": "darkrpg.defense.1"
    },
    {
      "key": "darkrpg.flatdefense.1"
    },
    {
      "key": "darkrpg.stamina.1"
    }
  ],
  "soulCurrency": [
    {
      "id": "darkrpg.souls"
    }
  ]
}
```
## Properties
### Attribute ID
The unique identification of your attribute, used for coherency by the engine. can be any key name honestly.
### Attribute Name
The name of the attribute itself, shown in the /drpgprofile GUI.
### Attribute Description
The description of the attribute, can put anything in here, show's up in /drpgprofile GUI.
### Start Value
Does the player start with x attribute points already inside?
### Min Value / Max Value
The constraints of the attribute. 1 is always the minimum.  
Max value can go as far as you want it to be... Though... I'd advise against it.
### Aspects array
The aspects that this attribute has. Each aspect listed will give you that aspect's  
value * current attribute level. Do note that you can't repeat aspect names inside here.
### Soul Currency Array
This Attribute's cost currency for the system to calculate the next cost.  
Each attribute can have a different currency, or can have multiple currencies.  
Meaning you can make some cool additional costs.
### Example custom attribute tenebris.megahealth.json:
```json
{
  "attributeID": "tenebris.megahealth",
  "attributeName": "Mega Health",
  "attributeDescription": "Gives you a lotta health and some defenses.",
  "startValue": 1.0,
  "minValue": 1.0,
  "maxValue": 9999.0,
  "aspects": [
    {
      "key": "darkrpg.health.1"
    },
        {
      "key": "darkrpg.health.2"
    },
        {
      "key": "darkrpg.health.3"
    },
        {
      "key": "darkrpg.health.4"
    },
    {
      "key": "darkrpg.defense.3"
    },
    {
      "key": "darkrpg.flatdefense.3"
    }
  ],
  "soulCurrency": [
    {
      "id": "darkrpg.souls"
    }
  ]
}
```