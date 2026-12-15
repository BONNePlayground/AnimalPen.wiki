Default data packs that are shipped together with the mod:

- [animal_pen-datapack-fabric-1.18.2-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.18.2/animal_pen-datapack-fabric-1.18.2-2.6.0.zip)
- [animal_pen-datapack-fabric-1.19-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.19/animal_pen-datapack-fabric-1.19-2.6.0.zip)
- [animal_pen-datapack-fabric-1.19.1-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.19.1/animal_pen-datapack-fabric-1.19.1-2.6.0.zip)
- [animal_pen-datapack-fabric-1.19.3-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.19.3/animal_pen-datapack-fabric-1.19.3-2.6.0.zip)
- [animal_pen-datapack-fabric-1.19.4-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.19.4/animal_pen-datapack-fabric-1.19.4-2.6.0.zip)
- [animal_pen-datapack-fabric-1.20-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.20/animal_pen-datapack-fabric-1.20-2.6.0.zip)
- [animal_pen-datapack-fabric-1.20.2-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.20.2/animal_pen-datapack-fabric-1.20.2-2.6.0.zip)
- [animal_pen-datapack-fabric-1.20.4-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.20.4/animal_pen-datapack-fabric-1.20.4-2.6.0.zip)
- [animal_pen-datapack-fabric-1.20.6-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.20.6/animal_pen-datapack-fabric-1.20.6-2.6.0.zip)
- [animal_pen-datapack-fabric-1.21-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.21/animal_pen-datapack-fabric-1.21-2.6.0.zip)
- [animal_pen-datapack-fabric-1.21.2-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.21.2/animal_pen-datapack-fabric-1.21.2-2.6.0.zip)
- [animal_pen-datapack-fabric-1.21.4-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.21.4/animal_pen-datapack-fabric-1.21.4-2.6.0.zip)
- [animal_pen-datapack-fabric-1.21.5-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.21.5/animal_pen-datapack-fabric-1.21.5-2.6.0.zip)
- [animal_pen-datapack-fabric-1.21.6-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.21.6/animal_pen-datapack-fabric-1.21.6-2.6.0.zip)
- [animal_pen-datapack-fabric-1.21.9-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.21.9/animal_pen-datapack-fabric-1.21.9-2.6.0.zip)
- [animal_pen-datapack-fabric-1.21.11-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-1.21.11/animal_pen-datapack-fabric-1.21.11-2.6.0.zip)
- [animal_pen-datapack-26.1-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-26.1/animal_pen-datapack-26.1-2.6.0.zip)
- [animal_pen-datapack-26.2-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-26.2/animal_pen-datapack-26.2-2.6.0.zip)
- [animal_pen-datapack-26.3-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-26.3/animal_pen-datapack-26.3-2.6.0.zip)
- [animal_pen-datapack-26.4-2.6.0.zip](https://github.com/BONNePlayground/AnimalPen/releases/download/2.6.0-26.4/animal_pen-datapack-26.4-2.6.0.zip)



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