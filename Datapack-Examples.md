Default data packs that are shipped together with the mod:

- [animal_pens_2.3.0_1.18.2_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.18.2/animal_pens_2.3.0_1.18.2_default_datapack.zip)
- [animal_pens_2.3.0_1.19_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.19/animal_pens_2.3.0_1.19_default_datapack.zip)
- [animal_pens_2.3.0_1.19.1_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.19.1/animal_pens_2.3.0_1.19.1_default_datapack.zip)
- [animal_pens_2.3.0_1.19.3_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.19.3/animal_pens_2.3.0_1.19.3_default_datapack.zip)
- [animal_pens_2.3.0_1.19.4_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.19.4/animal_pens_2.3.0_1.19.4_default_datapack.zip)
- [animal_pens_2.3.0_1.20_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.20/animal_pens_2.3.0_1.20_default_datapack.zip)
- [animal_pens_2.3.0_1.20.2_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.20.2/animal_pens_2.3.0_1.20.2_default_datapack.zip)
- [animal_pens_2.3.0_1.20.4_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.20.4/animal_pens_2.3.0_1.20.4_default_datapack.zip)
- [animal_pens_2.3.0_1.20.6_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.20.6/animal_pens_2.3.0_1.20.6_default_datapack.zip)
- [animal_pens_2.3.0_1.21_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.21/animal_pens_2.3.0_1.21_default_datapack.zip)
- [animal_pens_2.3.0_1.21.2_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.21.2/animal_pens_2.3.0_1.21.2_default_datapack.zip)
- [animal_pens_2.3.0_1.21.4_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.21.4/animal_pens_2.3.0_1.21.4_default_datapack.zip)
- [animal_pens_2.3.0_1.21.5_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.21.5/animal_pens_2.3.0_1.21.5_default_datapack.zip)
- [animal_pens_2.3.0_1.21.6_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.21.6/animal_pens_2.3.0_1.21.6_default_datapack.zip)
- [animal_pens_2.3.0_1.21.9_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.21.9/animal_pens_2.3.0_1.21.9_default_datapack.zip)
- [animal_pens_2.3.0_1.21.11_default_datapack.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.3.0-1.21.11/animal_pens_2.3.0_1.21.11_default_datapack.zip)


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