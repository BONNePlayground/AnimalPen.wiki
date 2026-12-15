# Mod Developers

This page is for mods that want to add Animal Pen support for their own animals.

Most things can be done with data files alone:

- Let your mobs be picked up: [[Entity-Tags]]
- Add interactions for your mobs: [[Animal-Interactions]] and [[Animal-Interaction-Format]]

Use `required_mods` in the interaction file if it is shipped in a datapack that does not depend on your mod:

```json
{
  "required_mods": [ "mymod" ],
  "entity": "mymod:custom_animal",
  "interactions": [ ... ]
}
```

To add animal pens for your own wood types, your own aquariums and aviaries, or mob animations, see [[Addon-API]].

The rest of this page covers what needs code.

---

## Custom Functions

Interaction functions (`run_functions` and `finish_functions`) are stored in the `animal_pen:entity_function` registry. Your mod can register its own functions and use them in interaction files like the built-in ones.

### 1. Implement `EntityFunction`

`lv.id.bonne.animalpen.processing.function.api.EntityFunction` has three methods, one for each way an interaction can run:

| Method | Called when |
|--------|-------------|
| `interactPlayer(...)` | A player performs the interaction. By default calls `processFunction`. |
| `interactDispenser(...)` | A dispenser performs the interaction. By default calls `processFunction`. |
| `processFunction(...)` | An interaction without items runs, or a cooldown finishes (`finish_functions`). By default does nothing. |
| `removedAnimals()` | Returns how many animals the function removes from the pen. Default `0`. |

Each method returns `true` if it changed data and the pen needs to be updated.

For functions that support only one trigger, implement one of the functional interfaces:
- `EntityFunction.PlayerEntityFunction` - player only
- `EntityFunction.ProcessEntityFunction` - every trigger goes through `processFunction`

The method parameters:

- `mob` - a mob created from the stored data. Changes to it are **not** saved automatically.
- `dataKey` and `dataValue` - the `key` and `value` fields from the function entry in JSON. Both can be `null`.
- The stored pen data. Its type depends on the Minecraft version, see below.

If the function removes animals from the pen, return the amount from `removedAnimals()`. Animal Pen then won't run the interaction when it would go below the protected amount.

### Stored data: 1.18.2 - 1.20.4 (NBT)

The stored data is passed as `CompoundTag mobNBT`. It has two compound tags:

- `animal` - the saved mob. To keep mob changes, save the mob back into it.
- `animal_data` - Animal Pen data: `animal_count` (long), `cooldown` (compound) and the keys used by `data` conditions and `increment_key`.

**Example:** a function that multiplies the data key `key` by `value`.

```java
public class MultiplyDataKey implements EntityFunction.ProcessEntityFunction
{
    @Override
    public boolean processFunction(ServerLevel level,
        Mob mob,
        CompoundTag mobNBT,
        BlockPos blockPos,
        @Nullable String dataKey,
        @Nullable Value dataValue)
    {
        if (dataKey == null || dataValue == null)
        {
            return false;
        }

        CompoundTag animalData = mobNBT.getCompound("animal_data");
        animalData.putInt(dataKey, animalData.getInt(dataKey) * dataValue.getAsInt());
        mobNBT.put("animal_data", animalData);

        return true;
    }
}
```

To save changes made to `mob`:

```java
CompoundTag animalTag = new CompoundTag();
mob.save(animalTag);
mobNBT.put("animal", animalTag);
```

### Stored data: 1.20.6+ (Data Components)

Since 1.20.6 the stored data is passed as `ItemStack componentHolder`, and is kept in two data components (`lv.id.bonne.animalpen.items.component`):

| Component | Registry entry (`AnimalPenDataComponentRegistry`) | Content |
|-----------|---------------------------------------------------|---------|
| `animal_pen:mob` | `MOB_COMPONENT` | `StoredMob(entityType, tag)` - the saved mob |
| `animal_pen:mob_data` | `MOB_DATA_COMPONENT` | `StoredMobData(animalCount, properties, cooldowns)` - Animal Pen data |

Components are immutable records: read the component, create a new one with your changes and `set` it back. `properties` holds the keys used by `data` conditions and `increment_key`. They are integers only.

**Example:** the same function for 1.20.6+.

```java
public class MultiplyDataKey implements EntityFunction.ProcessEntityFunction
{
    @Override
    public boolean processFunction(ServerLevel level,
        Mob mob,
        ItemStack componentHolder,
        BlockPos blockPos,
        @Nullable String dataKey,
        @Nullable Value dataValue)
    {
        StoredMobData data = componentHolder.get(AnimalPenDataComponentRegistry.MOB_DATA_COMPONENT.get());

        if (data == null || dataKey == null || dataValue == null)
        {
            return false;
        }

        Map<String, Integer> properties = new HashMap<>(data.properties());
        properties.put(dataKey, properties.getOrDefault(dataKey, 0) * dataValue.getAsInt());

        componentHolder.set(AnimalPenDataComponentRegistry.MOB_DATA_COMPONENT.get(),
            StoredMobData.of(data.animalCount(), properties, data.cooldowns()));

        return true;
    }
}
```

To save changes made to `mob`:

```java
// 1.20.6 - 1.21.5
CompoundTag animalTag = new CompoundTag();
mob.saveWithoutId(animalTag);
animalTag.remove("UUID");
animalTag.remove("Pos");

// 1.21.6+
CompoundTag animalTag = AnimalPenVariantHelper.saveMob(mob);

componentHolder.set(AnimalPenDataComponentRegistry.MOB_COMPONENT.get(),
    StoredMob.of(mob.getType(), animalTag));
```

### 2. Register it

Register an `EntityFunctionEntry` in the `animal_pen:entity_function` registry.

**1.18.2 - 1.21.11 (Architectury):**

```java
public static final RegistrySupplier<EntityFunctionEntry> MULTIPLY_DATA_KEY =
    AnimalPenFunctionRegistry.ENTITY_FUNCTIONS.register(
        new ResourceLocation("mymod", "multiply_data_key"),
        () -> new EntityFunctionEntry(new MultiplyDataKey()));
```

On 1.21 - 1.21.9 create the id with `ResourceLocation.fromNamespaceAndPath("mymod", "multiply_data_key")`, and on 1.21.11 with `Identifier.fromNamespaceAndPath(...)`.

**26.1+ (no Architectury):** the registry is `AnimalPenRegistry.ENTITY_FUNCTIONS` (key `AnimalPenRegistry.ENTITY_FUNCTIONS_REGISTRY_KEY`). Register into it with your loader. Don't use Animal Pen's internal `Services.REGISTRY.registerFunction`, because on NeoForge it registers under the `animal_pen` namespace.

```java
// Fabric
Registry.register(AnimalPenRegistry.ENTITY_FUNCTIONS,
    Identifier.fromNamespaceAndPath("mymod", "multiply_data_key"),
    new EntityFunctionEntry(new MultiplyDataKey()));

// NeoForge
public static final DeferredRegister<EntityFunctionEntry> FUNCTIONS =
    DeferredRegister.create(AnimalPenRegistry.ENTITY_FUNCTIONS_REGISTRY_KEY, "mymod");

public static final DeferredHolder<EntityFunctionEntry, EntityFunctionEntry> MULTIPLY_DATA_KEY =
    FUNCTIONS.register("multiply_data_key", () -> new EntityFunctionEntry(new MultiplyDataKey()));
```

### 3. Use it

```json
"run_functions": [
  {
    "id": "mymod:set_mob_flag",
    "key": "Angry",
    "value": true
  }
]
```

Interaction files that use an unknown function fail to load. If your function is used by a datapack that does not depend on your mod, add `required_mods`.

---

## Sheared State

The `animal_pen:mob_set_sheared` function changes how a mob looks when it is sheared. It works on any mob that implements `lv.id.bonne.animalpen.processing.function.api.ShearStateAccessor`:

```java
public class MyAnimal extends Animal implements ShearStateAccessor
{
    @Override
    public void setShearedState(boolean sheared)
    {
        this.setSheared(sheared);
    }
}
```

For mobs from other mods, implement it with a mixin. Animal Pen does this for vanilla sheep:

```java
@Mixin(Sheep.class)
public abstract class SheepMixin implements ShearStateAccessor
{
    @Shadow
    public abstract void setSheared(boolean bl);

    @Override
    public void setShearedState(boolean sheared)
    {
        this.setSheared(sheared);
    }
}
```

Mobs without it are ignored by `mob_set_sheared`.

---

## Data Generation

`lv.id.bonne.animalpen.data.provider.AnimalInteractionProvider` can write interaction files from code. Build interactions with `AnimalInteractionBuilder`:

```java
AnimalInteraction feeding = AnimalInteractionBuilder.create("feeding").
    ingredient(CustomIngredient.of(Items.WHEAT)).
    even(true).
    consume(new ConsumerEntry.Consume(true)).
    conditions(new ConditionEntry.AmountCondition(Operator.GTE, 2)).
    runFunctions(FunctionKey.of(AnimalPenFunctionRegistry.FEEDING.get())).
    cooldown(new CooldownEntry.Linear(1160, 20, 6000)).
    textLines(TextEntry.ready("display.animal_pen.food_ready", CustomIngredient.of(Items.WHEAT))).
    textLines(TextEntry.cooldown("display.animal_pen.food_cooldown", CustomIngredient.of(Items.WHEAT))).
    redstoneBit(1).
    ordering(AnimalInteractionProvider.ORDER_FEEDING).
    build();
```

Then write it with one of these methods:

| Method | Output file |
|--------|-------------|
| `generateInteractionsPerInteractionName(...)` | `<entity>/<interactionName>.json` |
| `generateInteractionsPerEntityName(...)` | `<entity>.json` |
| `generateWithInteractions(...)` | **Deprecated.** Same as `generateInteractionsPerEntityName`. |

The parameters depend on the Minecraft version, as vanilla data generation changed in 1.19 and 1.19.3:

| Version | Signature | Output folder |
|---------|-----------|---------------|
| 1.18.2 | `void generateInteractionsPerInteractionName(Path basePath, HashCache cache, EntityType<?> entityType, String interactionName, List<AnimalInteraction> interactions, String... mods)` | The `basePath` you pass |
| 1.19 - 1.19.2 | `void generateInteractionsPerInteractionName(CachedOutput cache, EntityType<?> entityType, String interactionName, List<AnimalInteraction> interactions, String... mods)` | `data/<entity namespace>/animal_interactions/` |
| 1.19.3+ | `CompletableFuture<?> generateInteractionsPerInteractionName(CachedOutput cache, EntityType<?> entityType, String interactionName, List<AnimalInteraction> interactions, String... mods)` | `data/<entity namespace>/animal_interactions/` |

`generateInteractionsPerEntityName` takes the same parameters without `interactionName`. `mods` fills the `required_mods` field.

The provider is created with `new AnimalInteractionProvider(generator)` up to 1.19.2, and with `new AnimalInteractionProvider(packOutput, lookupProvider)` on 1.19.3+. On 1.19.3+ return the futures from your provider's `run` method.

We recommend `generateInteractionsPerInteractionName`, as Animal Pen uses the same layout for its default files. Datapacks can then override one interaction without copying all of them.

The provider also has helpers that create the same interactions Animal Pen uses for vanilla animals:

| Helper | Creates |
|--------|---------|
| `generateFood(food, stackLimit, ...)` | `feeding`, `feeding_not_enough` and `feeding_max_reached` |
| `generateAmbientSound(sound)` | `ambient` |
| `generateBucketable(bucketItem, resultItem, redstoneSignal)` | `bucketable_pickup` |
| `generateAttackTextDisplays(attackTools, drops, requirements...)` | Display-only `attack` |

The ordering values used by default interactions are available as `ORDER_FEEDING`, `ORDER_PRODUCE`, `ORDER_EXTRA`, `ORDER_ATTACK` and `ORDER_AMBIENT` (see [[Animal-Interaction-Format#ordering]]).
