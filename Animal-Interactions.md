# Animal Interactions
 
Animal Pen allows changing how animals interact using datapacks.
 
You can:
- Add a new interaction
- Override an existing interaction
- Remove an existing interaction
 
## Adding a New Interaction
 
Create the file:
 
```
<your_custom_datapack>/data/<your_datapack_id>/animal_interactions/<interaction_name>.json
```
 
**Example:**
 
```
data/my_datapack/animal_interactions/my_interaction.json
```

The file can have any name and can be in sub-folders. Interactions from all files that name the same `entity` are merged together.
 
## Modifying an Existing Interaction

Default interactions are stored as one file per entity and interaction:

```
data/minecraft/animal_interactions/<entity_id>/<interaction_name>.json
```

Override a default interaction by creating a file with the same path in your datapack:

```
<your_custom_datapack>/data/minecraft/animal_interactions/<entity_id>/<interaction_name>.json
```

**Example:** add a cooldown to cow milking, but keep the default feeding, attack and ambient sound.

```
data/minecraft/animal_interactions/cow/milk.json
```

```json
{
  "entity": "minecraft:cow",
  "interactions": [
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
      "cooldown": {
        "type": "static",
        "base": 1200
      },
      "text_lines": [
        {
          "short_text": "display.animal_pen.ready",
          "long_text": "display.animal_pen.full_ready",
          "result_item": [
            "minecraft:milk_bucket"
          ],
          "visibility": "ready"
        },
        {
          "short_text": "display.animal_pen.cooldown",
          "long_text": "display.animal_pen.milk_cooldown",
          "result_item": [
            "minecraft:milk_bucket"
          ],
          "visibility": "cooldown",
          "parameters": [
            "[cooldown]"
          ]
        }
      ],
      "sound": "minecraft:entity.cow.milk",
      "redstone_signal": 2,
      "ordering": 20
    }
  ]
}
```

The default files for cows are `cow/feeding.json`, `cow/milk.json`, `cow/attack.json` and `cow/ambient.json`. You can find all default files inside the mod jar or in the [[Datapack-Examples]].

## Removing an Existing Interaction

Override the default file with an empty interaction list:

```
data/minecraft/animal_interactions/cow/milk.json
```

```json
{
  "entity": "minecraft:cow",
  "interactions": []
}
```

> **Upgrading from older versions:** older Animal Pen versions stored all interactions of an entity in one file (`data/minecraft/animal_interactions/cow.json`). That file no longer exists, so a datapack that still overrides it now **adds** its interactions next to the defaults instead of replacing them. Move your changes into the per-interaction files.

## Interaction Format
 
The interaction JSON format is documented here:
 
https://github.com/BONNePlayground/AnimalPen/wiki/Animal-Interaction-Format
 
That page explains all available fields.
