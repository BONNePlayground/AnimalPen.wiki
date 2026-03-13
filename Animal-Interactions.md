# Animal Interactions
 
Animal Pen allows changing how animals interact using datapacks.
 
You can:
- Add a new interaction
- Override an existing interaction
 
## Adding a New Interaction
 
Create the file:
 
```
<your_custom_datapack>/data/<your_datapack_id>/animal_interactions/<interaction_name>.json
```
 
**Example:**
 
```
data/my_datapack/animal_interactions/my_interaction.json
```
 
## Modifying an Existing Interaction
 
Override a vanilla interaction file:
 
```
<your_custom_datapack>/data/minecraft/animal_interactions/<entity_id>.json
```
 
**Example:**
 
```
data/minecraft/animal_interactions/cow.json
```

```json
{
  "entity": "minecraft:cow",
  "interactions": [
    {
      "id": "feeding",
      "items": [
        "minecraft:wheat"
      ],
      "conditions": [
        {
          "operator": ">=",
          "value": 2,
          "type": "amount"
        }
      ],
      "even_entity_count": true,
      "consumer": {
        "limit_to_stack": true,
        "type": "consume"
      },
      "cooldown": {
        "base": 1160,
        "delta": 20,
        "limit": 6000,
        "type": "linear"
      },
      "text_lines": [
        {
          "result_item": [
            "minecraft:wheat"
          ],
          "visibility": "ready",
          "short_text": "display.animal_pen.ready",
          "long_text": "display.animal_pen.food_ready"
        },
        {
          "result_item": [
            "minecraft:wheat"
          ],
          "visibility": "cooldown",
          "parameters": [
            "[cooldown]"
          ],
          "short_text": "display.animal_pen.cooldown",
          "long_text": "display.animal_pen.food_cooldown"
        },
        {
          "result_item": [
            "minecraft:wheat"
          ],
          "visibility": "not_match",
          "parameters": [
            "2"
          ],
          "long_text": "display.animal_pen.requires_food"
        }
      ],
      "run_functions": [
        {
          "id": "animal_pen:feeding"
        }
      ],
      "redstone_signal": 1
    },
    {
      "id": "milk",
      "items": [
        "minecraft:bucket"
      ],
      "consumer": {
        "type": "replace"
      },
      "loot": {
        "id": "animal_pen:animal_interactions/bucket/milk_bucket",
        "drop_limit": 2147483647,
        "per_entity": false
      },
      "text_lines": [
        {
          "result_item": [
            "minecraft:milk_bucket"
          ],
          "visibility": "ready",
          "short_text": "display.animal_pen.ready",
          "long_text": "display.animal_pen.full_ready"
        },
        {
          "result_item": [
            "minecraft:milk_bucket"
          ],
          "visibility": "cooldown",
          "parameters": [
            "[cooldown]"
          ],
          "short_text": "display.animal_pen.cooldown",
          "long_text": "display.animal_pen.milk_cooldown"
        }
      ],
      "sound": "minecraft:entity.cow.milk",
      "redstone_signal": 2
    },
    {
      "id": "ambient",
      "cooldown": {
        "min": 1200,
        "max": 6000,
        "type": "random"
      },
      "sound": "minecraft:entity.cow.ambient"
    }
  ]
}
```



## Interaction Format
 
The interaction JSON format is documented here:
 
https://github.com/BONNePlayground/AnimalPen/wiki/Animal-Interaction-Format
 
That page explains all available fields.