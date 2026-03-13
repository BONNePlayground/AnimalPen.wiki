## Creating a Datapack

> 📖 New to datapacks? See the [[Minecraft Wiki guide on creating datapacks](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack)](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack).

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

> ✅ This is the default 1.18.2 datapack format.  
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