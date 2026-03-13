Default data packs that are shipped together with the mod:

- [animal_pens_2.3.0_1.18.2_default_datapack.zip](https://github.com/user-attachments/files/25975449/animal_pens_2.3.0_1.18.2_default_datapack.zip)


## Creating a Datapack

> 📖 New to datapacks? See the [Minecraft Wiki guide on creating datapacks](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack).

Create a datapack inside your world or global datapack folder.

**Example path:**

```
.minecraft/saves/<world>/datapacks/your_custom_datapack/
```

**Minimal structure:**

```
your_custom_datapack/
 ├─ pack.mcmeta
 └─ data/
```

**Example `pack.mcmeta`:**

```json
{
  "pack": {
    "pack_format": 9,
    "description": "Animal Pen custom datapack"
  }
}
```

> Use a different `pack_format` for newer Minecraft versions.

## Reloading Datapacks

After editing a datapack, reload it in-game:

```
/reload
```

To check which datapacks are active:

```
/datapack list
```