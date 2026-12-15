# Addon API

Available from Animal Pen 2.6.0, on every version from 1.18.2 to 26.4.

The addon API lets other mods, without mixins:

- add animal pens for their own wood types
- add their own aquariums and aviaries
- add or replace the animation of a mob shown in a pen, aquarium or aviary
- move a mob up or down inside the block

Animal Pen registers the blocks, their items and block entities. Everything else (models, textures, names,
loot tables, recipes, tags) comes from your mod, see [Resources](#resources).

Copper aviaries cannot be added: only the main aviary type.

---

## Setup

Create a class that implements `AnimalPenAddon`. It needs a public constructor without arguments.
Both methods are optional: implement only what you need.

```java
public class MyAnimalPenAddon implements AnimalPenAddon
{
    @Override
    public void register(AnimalPenRegistrar registrar)
    {
        // Blocks. Called once on client and server.
    }


    @Override
    public void registerClient(AnimalPenClientRegistrar registrar)
    {
        // Animations and offsets. Called once, only on the client.
    }
}
```

Let Animal Pen find it:

| Loader | How |
|---|---|
| Fabric | Add it to the `animal_pen` entrypoint in `fabric.mod.json` |
| Forge (1.18.2 - 1.20.4) | Annotate the class with `@AnimalPenPlugin` |
| NeoForge (1.20.6+) | Annotate the class with `@AnimalPenPlugin` |

```json
"entrypoints": {
  "animal_pen": [ "com.example.mymod.MyAnimalPenAddon" ]
}
```

```java
@AnimalPenPlugin
public class MyAnimalPenAddon implements AnimalPenAddon
```

Animal Pen calls the addon while it registers its own blocks, so mod load order does not matter.
Animal Pen can stay an optional dependency: if it is not installed, the class is never loaded.

The same class is loaded on a dedicated server. Keep client classes inside `registerClient`: do not use them in
fields or method signatures of the addon class.

---

## Blocks

```java
@Override
public void register(AnimalPenRegistrar registrar)
{
    registrar.registerPen(MyWoodTypes.REDWOOD, () -> ...properties...);
    registrar.registerAquarium("deep", () -> ...properties...);
    registrar.registerAviary("bamboo", () -> ...properties...);
}
```

### Block ids

All blocks are registered in your mod's namespace:

| Method | Block id |
|---|---|
| `registerPen(woodType, ...)` | `<modid>:animal_pen_<wood>` |
| `registerAquarium(name, ...)` | `<modid>:aquarium_<name>` |
| `registerAviary(name, ...)` | `<modid>:aviary_<name>` |

- `<modid>` is the id of the mod that owns the addon.
- A namespace in the name is dropped. Modded wood types usually have one: wood type `othermod:redwood` gives
  `<modid>:animal_pen_redwood`.
- A block whose id is already taken is skipped and a warning is logged. This includes two names that differ only
  in their namespace (`a:redwood` and `b:redwood`). Only one pen can exist per wood type.

### Block properties

The second argument is a supplier of block properties.

- It must return a **new** properties object every time it is called.
- The properties must include `noOcclusion()`.
- From 1.21.2, do not call `setId(...)`: Animal Pen sets the block id.

Built-in blocks use these properties. Copying them keeps your blocks consistent:

**Animal pen**

| Version | Properties |
|---|---|
| 1.18.2 - 1.19.4 | `BlockBehaviour.Properties.of(Material.WOOD, MaterialColor.WOOD).strength(1.0f).sound(SoundType.WOOD).noOcclusion()` |
| 1.20 - 26.3 | `BlockBehaviour.Properties.of().mapColor(MapColor.WOOD).strength(1.0f).sound(woodType.soundType()).noOcclusion()` |
| 26.4 | `BlockBehaviour.Properties.of().mapColor(MapColor.WOOD).strength(1.0f).sound(woodType.blockSoundSet()).noOcclusion()` |

**Aquarium** (aviary is the same with `SoundType.METAL` / `BlockSoundSets.METAL`)

| Version | Properties |
|---|---|
| 1.18.2 - 1.20.2 | `BlockBehaviour.Properties.copy(Blocks.GLASS).strength(1.0f).sound(SoundType.GLASS).noOcclusion()` |
| 1.20.4 - 1.21.1 | `BlockBehaviour.Properties.ofFullCopy(Blocks.GLASS).strength(1.0f).sound(SoundType.GLASS).noOcclusion()` |
| 1.21.2 - 26.3 | `BlockBehaviour.Properties.ofFullCopy(Blocks.LOOM).strength(1.0f).sound(SoundType.GLASS).noOcclusion()` |
| 26.4 | `BlockBehaviour.Properties.ofFullCopy(Blocks.LOOM).strength(1.0f).sound(BlockSoundSets.GLASS).noOcclusion()` |

### Resources

Animal Pen registers only the blocks and their items. Everything else lives in your mod's own namespace, like
your other blocks. For every block, your mod ships:

- block state (`assets/<modid>/blockstates/animal_pen_redwood.json`) and block model
- item model
- language entry (`block.<modid>.animal_pen_redwood`)
- loot table (`data/<modid>/loot_table/blocks/animal_pen_redwood.json`, `loot_tables` before 1.21)
- recipe, if it can be crafted
- tags (these are Animal Pen's tags, in the `animal_pen` namespace):

| Block | Block tag | Item tag |
|---|---|---|
| Animal pen | `animal_pen:animal_pens` | `animal_pen:animal_pens` |
| Aquarium | `animal_pen:aquariums` | - |
| Aviary | `animal_pen:aviaries` | `animal_pen:aviaries` |

The tags are what make Animal Pen treat the block as a pen, aquarium or aviary: attack tools, dispensers
and aquarium collision use them. A block missing from its tag will not work correctly.

Start from Animal Pen's own block state and models for the same block type and change the textures.
On 26.1 and newer the render layer comes from the model's `render_type`: aquariums use
`minecraft:translucent`, aviaries `minecraft:cutout`. Animal Pen's own models already set it.

---

## Mob animations

Mobs in a pen, aquarium or aviary are frozen in place. Some mobs need help to look alive: wings that flap,
tentacles that move, a swimming pose. A **mob animation** changes the mob's animation fields every time the
mob is rendered.

```java
@Override
public void registerClient(AnimalPenClientRegistrar registrar)
{
    registrar.registerAviaryAnimation(MyEntities.BAT_BIRD, mob ->
    {
        if (mob instanceof BatBird bird)
        {
            bird.flyAnimationState.startIfStopped(bird.tickCount);
        }
    });
}
```

| Method | Used in |
|---|---|
| `registerPenAnimation(entityType, animator)` | animal pens |
| `registerAquariumAnimation(entityType, animator)` | aquariums |
| `registerAviaryAnimation(entityType, animator)` | aviaries |

- The animator is a `MobDisplayAnimator` (`void animate(Mob mob)`), usually a lambda.
- It runs on the client, once per game tick while the mob is displayed.
- Registering a mob that already has an animation (including Animal Pen's built-in ones) replaces it.
  Addons are called after the built-in animations are added.

## Vertical offset

Each method has a second form with a vertical offset, for mobs that sit too high or too low in the block:

```java
// Animation and offset
registrar.registerAquariumAnimation(MyEntities.SHARK, mob -> ..., -0.1f);

// Only the offset. The current animation is kept, so this also works for vanilla mobs.
registrar.registerAquariumAnimation(EntityType.SQUID, null, 0.1f);
```

- The offset is in blocks: positive moves the mob up, negative down.
- It is applied before the mob is scaled, so `0.1f` is always a tenth of a block, whatever the size settings.
- Pass `null` as the animator to only move the mob.
- The form without an offset sets the offset back to `0`. Register an animation and an offset for the same
  mob in one call.

---

## Full example

```java
@AnimalPenPlugin
public class MyAnimalPenAddon implements AnimalPenAddon
{
    @Override
    public void register(AnimalPenRegistrar registrar)
    {
        // mymod:animal_pen_redwood
        registrar.registerPen(MyWoodTypes.REDWOOD, () ->
            BlockBehaviour.Properties.of().
                mapColor(MapColor.COLOR_RED).
                strength(1.0f).
                sound(SoundType.WOOD).
                noOcclusion());

        // mymod:aquarium_deep
        registrar.registerAquarium("deep", () ->
            BlockBehaviour.Properties.ofFullCopy(Blocks.LOOM).
                strength(1.0f).
                sound(SoundType.GLASS).
                noOcclusion());
    }


    @Override
    public void registerClient(AnimalPenClientRegistrar registrar)
    {
        registrar.registerAquariumAnimation(MyEntities.SHARK, mob ->
            mob.walkAnimation.update(0.6f, 0.4f, 1.0F), -0.1f);
    }
}
```

The example is for 1.21.2 - 26.3, see [Block properties](#block-properties) for other versions. The `walkAnimation`
field exists from 1.19.4. Animation field names change between Minecraft versions: check your
version's `Mob` / `LivingEntity` fields.
