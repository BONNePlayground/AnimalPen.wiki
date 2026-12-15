# Configuration

Animal Pen settings are stored in:

```
config/animal_pen_config.json
```

The file is created with default values on the first start. You can also change the settings in game: on Fabric through **Mod Menu**, on Forge and NeoForge through the **Mods** list.

## Commands

Both commands require permission level 1.

| Command | Description |
|---------|-------------|
| `/animal_pen reload` | Reloads the config file from disk. |
| `/animal_pen reset` | Resets the config file to default values. |

> Interactions, tags and loot tables are datapack files. Reload them with `/reload`, not with `/animal_pen reload`.

## Options

### Gameplay

| Option | Default | Description |
|--------|---------|-------------|
| `animal_limit_in_pen` | `0` | Maximal amount of animals in one pen, aquarium or aviary. `0` removes the limit. Amount conditions with `value` of `0` or below use this limit (see [[Animal-Interaction-Format#conditions]]). |
| `attack_cooldown` | `5` | Cooldown in game ticks between attacks a player can make on a pen. |
| `drop_experience` | `true` | If killing animals in pens, aviaries and aquariums drops experience. |
| `block_dispenser_interaction` | `false` | If `true`, dispensers can't interact with pens, aviaries and aquariums. |
| `max_stored_animal_variants` | `16` | How many different animal variants can be stored per item. Players can't store more different variants than this. Large values increase item NBT size. |
| `trigger_advancements` | `false` | If pen interactions trigger advancements. Triggered criteria: `player_interacted_with_entity`, `bred_animals`, `filled_bucket`, `player_killed_entity`. |
| `increase_statistics` | `false` | If pen interactions increase statistics: Animals Bred, Mob Kills, Use Item, Kill Entity. |

### Display

These options only change how pens look, so each player's own config file is used for them.

| Option | Default | Description |
|--------|---------|-------------|
| `show_cooldowns_while_crouching` | `false` | If `true`, interaction text above the block is shown only while crouching. If `false`, it is always visible. |
| `show_all_interactions_above` | `false` | If `true`, all interaction text lines are shown above the block. If `false`, only interactions with a cooldown are shown above the block. The full list is always visible in the interaction menu. |
| `animal_pen_mob_size` | `0.33` | Size of the mob displayed in an animal pen. |
| `aquarium_mob_size` | `0.33` | Size of the mob displayed in an aquarium. |
| `aviary_mob_size` | `0.33` | Size of the mob displayed in an aviary. |
| `animal_pen_mob_can_grow` | `false` | If the displayed mob in an animal pen grows with the animal count. |
| `aquarium_mob_can_grow` | `false` | If the displayed mob in an aquarium grows with the animal count. |
| `aviary_mob_can_grow` | `false` | If the displayed mob in an aviary grows with the animal count. |
| `growth_multiplier` | `0.001` | How much the displayed mob grows per animal. Used only when one of the `*_can_grow` options is enabled. |

### Other

| Option | Default | Description |
|--------|---------|-------------|
| `debug` | `false` | Writes extra debug messages to the log (at debug log level) to help find problems. |

## Example

```json
{
  "attack_cooldown": 5,
  "animal_limit_in_pen": 0,
  "animal_pen_mob_can_grow": false,
  "animal_pen_mob_size": 0.33,
  "aquarium_mob_can_grow": false,
  "aquarium_mob_size": 0.33,
  "aviary_mob_can_grow": false,
  "aviary_mob_size": 0.33,
  "growth_multiplier": 0.001,
  "max_stored_animal_variants": 16,
  "trigger_advancements": false,
  "increase_statistics": false,
  "show_cooldowns_while_crouching": false,
  "show_all_interactions_above": false,
  "block_dispenser_interaction": false,
  "drop_experience": true,
  "debug": false
}
```
