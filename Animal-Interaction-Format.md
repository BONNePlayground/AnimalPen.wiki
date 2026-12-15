# Custom Animal Interactions Guide

## Overview

This guide explains how to create custom data-driven animal interactions. Interactions are defined in JSON files that specify which items trigger them, which conditions must be met, what rewards are given, and much more.

## Table of Contents

1. [File Location](#file-location)
2. [Basic Structure](#basic-structure)
3. [Required Fields](#required-fields)
4. [Optional Fields](#optional-fields)
5. [Consumer Types](#consumer-types)
6. [Conditions](#conditions)
7. [Requirements](#requirements)
8. [Ordering](#ordering)
9. [Cooldown Types](#cooldown-types)
10. [Loot Configuration](#loot-configuration)
11. [Functions](#functions)
12. [Text Entries](#text-entries)
13. [Display-Only Interactions](#display-only-interactions)
14. [Complete Examples](#complete-examples)
15. [Common Issues](#common-issues)

---

## File Location

Place your interaction JSON files in your datapack or mod at:

```
data/<namespace>/animal_interactions/<path>.json
```

Every file must name the entity it adds interactions to:

```json
{
  "entity": "<entity_id>",
  "required_mods": [ "<mod_id>" ],
  "interactions": [
    ...
  ]
}
```

- **`entity`** (required): The entity these interactions belong to.
- **`required_mods`** (optional): The file is loaded only if all listed mods are present. Use this for interactions with modded items or entities, so the file does not fail to load when the mod is missing.
- **`interactions`**: The list of interactions.

Interactions from **all files** that name the same entity are merged together, so the file name and folder do not matter for loading.

Animal Pen ships its default interactions as one file per entity and interaction:

```
data/minecraft/animal_interactions/<entity>/<interaction>.json
```

For example `data/minecraft/animal_interactions/cow/feeding.json`, `cow/milk.json`, `cow/attack.json` and `cow/ambient.json`. Use the same path in your datapack to override a single default interaction. See [[Animal-Interactions]].

---

## Basic Structure

An animal interaction is defined in JSON format with the following basic structure:

```json
{
  "id": <name>,
  "items": [ ... ],
  "conditions": [ ... ],
  "requirements": [ ... ],
  "even_entity_count": <true|false>,
  "consumer": { ... },
  "loot": { ... },
  "cooldown": { ... },
  "text_lines": [ ... ],
  "run_functions": [ ... ],
  "finish_functions": [ ... ],
  "sound": <sound_id>,
  "redstone_signal": [0-3],
  "ordering": <integer>
}
```

---

## Required Fields

### `id` (string)
An identifier for this interaction. Used internally to track cooldowns. Interactions of the same entity that share an `id` also share a cooldown.

**Example:**
```json
"id": "feeding"
```

---

## Optional Fields

### `items` (list)
Defines what items can trigger this interaction. If omitted, the interaction has no item and runs automatically in the background whenever its requirements and conditions are met and it is not on cooldown (for example, ambient sounds).

You can define as many items as you want. Each entry can be:
- an item id: `"minecraft:wheat"`
- an item tag, prefixed with `#`: `"#minecraft:fishes"`
- a full item stack object, when the item must have specific NBT data

**Example:**
```json
"items": [
  "minecraft:wheat",
  "#minecraft:fishes"
]
```

**Example - item with NBT (1.18.2 - 1.20.4 format):**
```json
"items": [
  {
    "id": "minecraft:potion",
    "Count": 1,
    "tag": { "Potion": "minecraft:water" }
  }
]
```
The item stack object uses the vanilla item stack format of your Minecraft version (1.20.5+ uses `count` and `components` instead of `Count` and `tag`).

When an item stack has data set, the held item must contain all of that data to match. Extra data on the held item is allowed. Durability is ignored.

### `conditions` (list)
Conditions that must be met for the interaction to be performed. See [Conditions](#conditions).

### `requirements` (list)
Conditions that decide if the interaction exists for this animal at all. See [Requirements](#requirements).

### `even_entity_count` (boolean)
When set to `true`, the interaction will only work on an even number of entities. If there's an odd number, one entity will be excluded from the interaction.

**Default:** `false`

**Example:**
```json
"even_entity_count": true
```

### `consumer` (object)
Defines how items are consumed during the interaction. There are four consumer types available.

**Default:** Interact mode (item is not consumed)

See the [Consumer Types](#consumer-types) section for detailed information about each type.

### `redstone_signal` (integer)
The bit index of the redstone signal affected by this interaction. Bit `0` is always used for "animal is present", so only values `1` to `3` change the signal. See [[Redstone-Signal-Output]].

**Default:** `0` (does not affect the signal)

**Example:**
```json
"redstone_signal": 1
```

### `sound` (ResourceLocation)
A sound effect to play when the interaction is performed.

**Example:**
```json
"sound": "minecraft:entity.cow.ambient"
```

### `ordering` (integer)
The order in which interactions are processed and displayed. Lower values go first. See [Ordering](#ordering).

**Default:** `0`

**Example:**
```json
"ordering": 20
```

---

## Consumer Types

Consumer types determine how items are handled when an interaction is performed. There are four types available:

### 1. **Interact**
The item is not consumed or damaged - it's just used to trigger the interaction.

```json
"consumer": {
  "type": "interact"
}
```

**Use case:** Items that shouldn't be consumed

---

### 2. **Damage**
The item takes durability damage but is not consumed.

```json
"consumer": {
  "type": "damage",
  "damage": 1
}
```

**Fields:**
- **`damage`** (integer): Amount of durability damage to apply

**Use case:** Shears, tools, or any item that should degrade with use

**Example:**
```json
"consumer": {
  "type": "damage",
  "damage": 5
}
```
*Item takes 5 durability damage per interaction*

---

### 3. **Consume**
The item is consumed (removed from inventory).

```json
"consumer": {
  "type": "consume",
  "limit_to_stack": true
}
```

**Fields:**
- **`limit_to_stack`** (boolean):
  - `true`: Only consume items from the held stack
  - `false`: Consume items from entire inventory if needed

**Use case:** Food items

**Example - Limited to Hand:**
```json
"consumer": {
  "type": "consume",
  "limit_to_stack": true
}
```
*Only uses items from the stack in hand. If you have 6 wheat in hand and 20 animals, only 6 animals will be fed.*

**Example - Full Inventory:**
```json
"consumer": {
  "type": "consume",
  "limit_to_stack": false
}
```
*Searches entire inventory for items. If you have 5 wheat in hand and 15 in inventory with 20 animals, all 20 animals will be fed.*
This option is needed for non-stacked items, like a bucket of fish to feed axolotl. Only items that match the interaction `items` are counted and consumed.

---

### 4. **Replace**
The item is replaced with the first loot item generated. Remaining loot items are dropped.

```json
"consumer": {
  "type": "replace"
}
```

**Use case:** Buckets (empty bucket → milk bucket), bottles (empty bottle → honey bottle), containers

**How it works:**
1. If loot is generated, the first item replaces the held item
2. Any additional loot items are dropped on the ground
3. If no loot is generated, the item is consumed like normal

**Example - Milking with Bucket:**
```json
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
    "drop_limit": 1,
    "per_entity": false
  }
}
```
*Empty bucket in hand is replaced with milk bucket (first loot item)*

---

### Consumer Type Comparison

| Type | Item Consumed? | Item Damaged? | Uses Inventory? | Replaces Item? |
|------|---------------|---------------|-----------------|----------------|
| **Interact** | ❌ No | ❌ No | ❌ No | ❌ No |
| **Damage** | ❌ No | ✅ Yes | ❌ No | ❌ No |
| **Consume** | ✅ Yes | ❌ No | ⚙️ Configurable | ❌ No |
| **Replace** | ✅ Yes (if no loot) | ❌ No | ❌ No | ✅ Yes (with loot) |

---

## Conditions

Conditions determine when an interaction can be performed. All conditions must be satisfied for the interaction to trigger.

If conditions are not met, the interaction is still shown to the player: text lines with `not_match` visibility are displayed. If you want to hide the interaction completely, use [Requirements](#requirements) instead.

### Condition Types

#### 1. **Amount Condition**
Checks the number of animals in the pen.

```json
{
  "type": "amount",
  "operator": ">=",
  "value": 2
}
```

A `value` of `0` or below means the maximal animal count from the mod config. For example, this condition matches when the pen is full:

```json
{
  "type": "amount",
  "operator": ">=",
  "value": -1
}
```

#### 2. **Mob Condition**
Checks NBT data directly on the mob entity.

```json
{
  "type": "mob",
  "key": "Type",
  "operator": "match",
  "value": "brown"
}
```

#### 3. **Data Condition**
Checks custom data stored in the animal pen's data storage (for example, values changed by the `animal_pen:increment_key` function). On Minecraft 1.20.6+ this storage holds integers only.

```json
{
  "type": "data",
  "key": "last_feeding_increment",
  "operator": ">",
  "value": 2
}
```

#### 4. **Protection Condition**
Matches when at least one animal can be removed from the pen without going below its protected amount. It has no other fields.

```json
{
  "type": "protection"
}
```

Interactions whose functions remove animals (like `animal_pen:bucketable_pickup`) always respect the protected amount, even without this condition. Use this condition to show text lines when animals are protected.

### Available Operators

- `=` - Equal to
- `!=` - Not equal to
- `<` - Less than
- `<=` - Less than or equal to
- `>` - Greater than
- `>=` - Greater than or equal to
- `has` - Check if key exists (use with mob conditions). Value `true` matches when the key exists, `false` when it is missing.
- `match` - Check if key value matches the given text.

`=`, `!=`, `<`, `<=`, `>` and `>=` compare numbers. Use `match` to compare text.

### Example with Multiple Conditions

```json
"conditions": [
  {
    "key": "EffectId",
    "operator": "has",
    "value": true,
    "type": "mob"
  },
  {
    "key": "Type",
    "operator": "match",
    "value": "brown",
    "type": "mob"
  }
]
```

---

## Requirements

Requirements use the same format and types as [Conditions](#conditions), but they decide if the interaction applies to the animal at all.

| | Conditions fail | Requirements fail |
|---|---|---|
| Interaction can be performed | ❌ No | ❌ No |
| `not_match` text lines shown | ✅ Yes | ❌ No |
| Any text lines shown | ✅ Yes | ❌ No |
| Affects redstone signal | ❌ No | ❌ No |

Use requirements for interactions that only some animals of an entity type have. For example, only brown mooshrooms can make suspicious stew, so red mooshrooms should not show "needs a flower" text at all:

```json
"requirements": [
  {
    "type": "mob",
    "key": "Type",
    "operator": "match",
    "value": "brown"
  }
]
```

---

## Ordering

`ordering` controls the order in which interactions of an entity are processed and displayed. Lower values go first. Interactions with the same value keep the order in which they were loaded.

When the player uses an item, the first interaction (by ordering) that accepts the item, is not on cooldown and meets all requirements and conditions is performed. Text lines are displayed in the same order.

The default interactions use these values:

| Value | Used for |
|------:|----------|
| `10` | Feeding |
| `20` | Producing items (milk, wool, eggs, bucket pickup...) |
| `30` | Extra interactions (dyeing, mooshroom flowers...) |
| `80` | Attack information |
| `90` | Ambient sounds |

Interactions without `ordering` use `0`, so they come before all default interactions.

---

## Cooldown Types

Cooldowns prevent interactions from being used too frequently. There are three types:

### 1. **Static Cooldown**
A fixed cooldown regardless of animal count.

```json
"cooldown": {
  "type": "static",
  "base": 6000
}
```
*Cooldown: 6000 ticks (5 minutes) always*

### 2. **Linear Cooldown**
Cooldown scales with the number of animals.

```json
"cooldown": {
  "type": "linear",
  "base": 1200,
  "delta": -100,
  "limit": 200
}
```
*Starts at 1200 ticks, decreases by 100 per animal, minimum 200 ticks*

- **Positive delta**: Cooldown increases with more animals (use `limit` as maximum)
- **Negative delta**: Cooldown decreases with more animals (use `limit` as minimum)

### 3. **Randomized Cooldown**
Random cooldown between min and max values.

```json
"cooldown": {
  "type": "random",
  "min": 1200,
  "max": 2400
}
```
*Random cooldown between 1200-2400 ticks (1-2 minutes)*

---

## Loot Configuration

The loot system determines what items are generated when the interaction is performed.

```json
"loot": {
  "id": "animal_pen:animal_interactions/shear/wool",
  "drop_limit": 320,
  "per_entity": true
}
```

### Fields

- **`id`** (ResourceLocation): The loot table to use. It should be a `GIFT` type loot table
- **`drop_limit`** (integer): Maximum number of items to drop
- **`per_entity`** (boolean):
  - `true`: Roll loot table once per animal
  - `false`: Roll loot table once per interaction item

### Example: Wool from Sheep

```json
"loot": {
  "id": "animal_pen:animal_interactions/shear/wool",
  "drop_limit": 320,
  "per_entity": true
}
```

---

## Functions

Functions are executed when the interaction occurs. They can modify mob data, trigger effects, and more.
Functions are Registry-based, and mods can introduce their own functions to run.

Each function entry has:
- **`id`** (required): The function id
- **`key`** (optional): A data key used by the function
- **`value`** (optional): A value used by the function (number, boolean or text)

### Run Functions
Executed immediately when interaction is triggered.

```json
"run_functions": [
  {
     "id": "animal_pen:feeding"
  },
  {
     "id": "animal_pen:increment_key",
     "key": "pollen_level",
     "value": -5
  }
]
```

### Finish Functions
Executed after the cooldown completes.

```json
"finish_functions": [
  {
     "id": "animal_pen:increment_key",
     "key": "pollen_level"
  }
]
```

### Function Types

Functions are separated in 3 different types by what can trigger them: Player, Dispenser and Trigger (run functions of interactions without items, and finish functions).

By default, there are 10 functions (11 on Minecraft 1.19.1+):

| Function | Triggered by | Description |
|----------|--------------|-------------|
| `animal_pen:feeding` | Player, Dispenser | Increases mob count by half of the consumed items. Stores the increase in the `last_feeding_increment` data key. |
| `animal_pen:duplicate` | Player, Dispenser | **1.19.1+ only.** Like `feeding`, but adds one animal per consumed item (used for allay duplication). |
| `animal_pen:mob_set_sheared` | All 3 | Changes mob sheared status to `value` (`true`/`false`). Requires code implementation in the mob (`ShearStateAccessor`). |
| `animal_pen:sheep_change_color` | Player, Dispenser | Changes sheep wool color to the color of the used dye. |
| `animal_pen:mooshroom_set_effect` | Player | Applies the effect of the used flower to the mooshroom. |
| `animal_pen:mooshroom_failed_effect` | Player | Shows smoke particles when the mooshroom already has an effect. |
| `animal_pen:mooshroom_remove_effect` | Player, Dispenser | Removes the effect from the mooshroom. |
| `animal_pen:bucketable_pickup` | Player, Dispenser | Picks up one bucketable mob (fish, axolotl, tadpole...) into the bucket. Removes one animal from the pen and respects the protected amount. |
| `animal_pen:increment_key` | All 3 | Increases the data key `key` by `value` (default `1`). Use a negative `value` to decrease it. |
| `animal_pen:turtle_drop_scute` | All 3 | Drops turtle scutes, one per animal added by the last feeding. |
| `animal_pen:drop_loot` | All 3 | Rolls the loot table given in `value` and drops the items (into a container below the pen if there is one). |

**Example - `drop_loot`:**
```json
"finish_functions": [
  {
    "id": "animal_pen:drop_loot",
    "value": "mymod:animal_interactions/my_drops"
  }
]
```

> **Removed:** `animal_pen:sheep_set_sheared` and `animal_pen:water_bucket_pickup` no longer exist. Use `animal_pen:mob_set_sheared` and `animal_pen:bucketable_pickup` instead.

---

## Text Entries

Text entries provide visual feedback to players about the interaction status.

```json
"text_lines": [
  {
    "short_text": "display.animal_pen.ready",
    "long_text": "interaction.mymod.feed_animals",
    "main_item": [
      "minecraft:wheat"
    ],
    "result_item": [
      "minecraft:egg"
    ],
    "visibility": "ready",
    "parameters": []
  }
]
```

### Fields

- **`short_text`**: Translation key for short display (above block). Optional - if omitted, the line is not shown above the block.
- **`long_text`**: Translation key for extended menu. Optional - if omitted, the line is not shown in the menu.
- **`main_item`**: Icon displayed in slot 1 (defaults to interaction item). Uses the same format as `items`.
- **`result_item`**: Icon displayed in slot 2. Uses the same format as `items`.
- **`visibility`** (required): When to show this text entry
  - `ready` - Conditions are met and interaction is not on cooldown (green)
  - `cooldown` - Conditions are met and interaction is on cooldown (white)
  - `not_match` - Conditions not met (gold)
  - `on_match` - Conditions are met, ignoring cooldown (gold)
- **`parameters`**: Additional values to display (see below)

Text lines are never shown when [requirements](#requirements) are not met.

### Parameters

Parameters are placeholders in your translation strings that get replaced with dynamic values.

```json
"parameters": ["[cooldown]", "[pollen_level]", "Static Text"]
```

- `[cooldown]` - Displays remaining cooldown time (MM:SS format)
- `[your_key]` - Displays value from animal data storage with key "your_key"
- Plain text - Displayed as-is

**Translation Example:**
```json
"display.animal_pen.food_cooldown": "%1$s §eFeeding in %3$s"
```
*Note: %1$s and %2$s are reserved for main_item and result_item icons*

---

## Display-Only Interactions

An interaction without `items` and without functions is never performed by the player. It can still have text lines, so you can use it only to show information.

The default `attack` interaction works like this. It shows which items can attack the pen and what the animal drops. Attacking itself is handled by the pen, not by the interaction (see [[Item-Tags]]).

```json
{
  "entity": "minecraft:cow",
  "interactions": [
    {
      "id": "attack",
      "conditions": [
        {
          "type": "protection"
        }
      ],
      "text_lines": [
        {
          "short_text": "display.animal_pen.protected",
          "long_text": "display.animal_pen.full_protected",
          "main_item": [
            "#animal_pen:can_attack_pen"
          ],
          "visibility": "not_match"
        },
        {
          "short_text": "display.animal_pen.attack",
          "long_text": "display.animal_pen.full_attack",
          "main_item": [
            "#animal_pen:can_attack_pen"
          ],
          "result_item": [
            "minecraft:beef",
            "minecraft:cooked_beef",
            "minecraft:leather"
          ],
          "visibility": "ready"
        }
      ],
      "ordering": 80
    }
  ]
}
```
*Shows "protected" when all animals are protected, otherwise shows the attack weapons and drops. Animals that drop no items show an experience bottle as their result.*

---

## Complete Examples

### Example 1: Simple Feeding Interaction

The default feeding is split into three interactions with the same `ordering`: the feeding itself, a hint when there are not enough animals, and a hint when the pen is full.

```json
{
  "entity": "minecraft:chicken",
  "interactions": [
    {
      "id": "feeding",
      "items": [
        "minecraft:wheat_seeds",
        "minecraft:melon_seeds",
        "minecraft:pumpkin_seeds",
        "minecraft:beetroot_seeds"
      ],
      "conditions": [
        {
          "type": "amount",
          "operator": ">=",
          "value": 2
        },
        {
          "type": "amount",
          "operator": "<",
          "value": -1
        }
      ],
      "even_entity_count": true,
      "consumer": {
        "type": "consume",
        "limit_to_stack": true
      },
      "cooldown": {
        "type": "linear",
        "base": 1160,
        "delta": 20,
        "limit": 6000
      },
      "text_lines": [
        {
          "short_text": "display.animal_pen.ready",
          "long_text": "display.animal_pen.food_ready",
          "result_item": [
            "minecraft:wheat_seeds",
            "minecraft:melon_seeds",
            "minecraft:pumpkin_seeds",
            "minecraft:beetroot_seeds"
          ],
          "visibility": "ready"
        },
        {
          "short_text": "display.animal_pen.cooldown",
          "long_text": "display.animal_pen.food_cooldown",
          "result_item": [
            "minecraft:wheat_seeds",
            "minecraft:melon_seeds",
            "minecraft:pumpkin_seeds",
            "minecraft:beetroot_seeds"
          ],
          "visibility": "cooldown",
          "parameters": [
            "[cooldown]"
          ]
        }
      ],
      "run_functions": [
        {
          "id": "animal_pen:feeding"
        }
      ],
      "redstone_signal": 1,
      "ordering": 10
    },
    {
      "id": "feeding_not_enough",
      "conditions": [
        {
          "type": "amount",
          "operator": "<",
          "value": 2
        }
      ],
      "text_lines": [
        {
          "long_text": "display.animal_pen.requires_food",
          "main_item": [
            "minecraft:wheat_seeds"
          ],
          "result_item": [
            "minecraft:wheat_seeds"
          ],
          "visibility": "on_match",
          "parameters": [
            "2"
          ]
        }
      ],
      "ordering": 10
    },
    {
      "id": "feeding_max_reached",
      "conditions": [
        {
          "type": "amount",
          "operator": ">=",
          "value": -1
        }
      ],
      "text_lines": [
        {
          "long_text": "display.animal_pen.reached_max",
          "main_item": [
            "minecraft:wheat_seeds"
          ],
          "result_item": [
            "minecraft:wheat_seeds"
          ],
          "visibility": "on_match"
        }
      ],
      "ordering": 10
    }
  ]
}
```

### Example 2: Random function that is constantly running in background

```json
{
  "id": "ambient",
  "sound": "minecraft:entity.chicken.ambient",
  "cooldown": {
    "type": "random",
    "min": 1200,
    "max": 6000
  },
  "ordering": 90
}
```

### Example 3: Shearing a white sheep

```json
{
  "id": "shearing",
  "items": [
    "minecraft:shears",
    "#forge:shears",
    "#c:shears"
  ],
  "requirements": [
    {
      "type": "mob",
      "key": "Color",
      "operator": "=",
      "value": 0
    }
  ],
  "consumer": {
    "type": "damage",
    "damage": 1
  },
  "loot": {
    "id": "animal_pen:animal_interactions/shear/wool",
    "drop_limit": 320,
    "per_entity": true
  },
  "run_functions": [
    {
      "id": "animal_pen:mob_set_sheared",
      "value": true
    }
  ],
  "finish_functions": [
    {
      "id": "animal_pen:mob_set_sheared",
      "value": false
    }
  ],
  "cooldown": {
    "type": "static",
    "base": 1200
  },
  "text_lines": [
    {
      "short_text": "display.animal_pen.ready",
      "long_text": "display.animal_pen.full_ready",
      "result_item": [
        "minecraft:white_wool"
      ],
      "visibility": "ready"
    },
    {
      "short_text": "display.animal_pen.cooldown",
      "long_text": "display.animal_pen.wool_cooldown",
      "result_item": [
        "minecraft:white_wool"
      ],
      "visibility": "cooldown",
      "parameters": [
        "[cooldown]"
      ]
    }
  ],
  "sound": "minecraft:entity.sheep.shear",
  "redstone_signal": 2,
  "ordering": 20
}
```
*The color check is a requirement, so sheep of other colors do not show white wool text at all.*

### Example 4: Bucket pickup

```json
{
  "id": "bucketable_pickup",
  "items": [
    "minecraft:water_bucket"
  ],
  "run_functions": [
    {
      "id": "animal_pen:bucketable_pickup"
    }
  ],
  "text_lines": [
    {
      "short_text": "display.animal_pen.ready",
      "long_text": "display.animal_pen.full_ready",
      "result_item": [
        "minecraft:cod_bucket"
      ],
      "visibility": "ready"
    },
    {
      "short_text": "display.animal_pen.protected",
      "long_text": "display.animal_pen.full_protected",
      "main_item": [
        "minecraft:water_bucket"
      ],
      "result_item": [
        "minecraft:cod_bucket"
      ],
      "visibility": "not_match"
    }
  ],
  "redstone_signal": 2,
  "ordering": 20
}
```
*`bucketable_pickup` removes an animal, so the interaction does not match when only protected animals are left, and the `not_match` line is shown.*

---

## Common Issues

**Interaction not triggering?**
- Check that all conditions and requirements are met
- Verify the item ingredient matches what you're using (including its NBT data, if set)
- Ensure there's no active cooldown
- Check if another interaction with lower `ordering` accepts the same item first
- Check the protected amount, if the interaction removes animals

**Cooldown not working?**
- Verify cooldown type and values are correct
- Check that the interaction ID is unique

**Text not displaying?**
- Ensure translation keys exist in your language files
- Check that visibility matches the current interaction state
- Check that requirements are met
- Verify parameters reference existing data keys

**File not loading?**
- Check the server log for `Failed to parse animal interaction entry`
- Check that all mods in `required_mods` are installed
- Make sure no removed function ids (`sheep_set_sheared`, `water_bucket_pickup`) are used
- `animal_pen:duplicate` exists only on Minecraft 1.19.1+
