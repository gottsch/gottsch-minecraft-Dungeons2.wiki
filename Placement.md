# Placement

A dungeon is an ordinary Minecraft structure, `dungeons2:dungeon`, so where and how often it appears is set by the same files that control vanilla structures.

## How often: `worldgen/structure_set/dungeons.json`

```json
{
  "structures": [ { "structure": "dungeons2:dungeon", "weight": 1 } ],
  "placement": {
    "type": "minecraft:random_spread",
    "spacing": 40,
    "separation": 16,
    "salt": 901002,
    "frequency": 0.9
  }
}
```

- **`spacing`** is the size, in chunks, of the grid cell each dungeon may be placed in. Lower it for more dungeons.
- **`separation`** is the minimum gap, in chunks, between two dungeons. It must be smaller than `spacing`.
- **`frequency`** is the chance that a grid cell gets a dungeon at all.
- **`salt`** keeps dungeon positions from lining up with other structures. Change it only if you want different positions on the same seed.

This is vanilla's own `random_spread` placement, and [the Minecraft wiki](https://minecraft.wiki/w/Structure_set) documents every field.

## Where: the biome tag

`tags/worldgen/biome/has_structure/dungeon.json` lists the biomes a dungeon may start in. Shipped, that's most land biomes, including the underground ones (lush caves, dripstone caves and the deep dark), but not oceans or rivers.

To add biomes, ship the same tag with `"replace": false` and your extra biomes; vanilla merges the lists. To restrict it, ship it with `"replace": true` and the full list you want. Tags from other mods work too:

```json
{
  "replace": false,
  "values": [ "minecraft:mushroom_fields", "#forge:is_wasteland" ]
}
```

## Turning dungeons off

Replace the biome tag with an empty list:

```json
{ "replace": true, "values": [] }
```

## The structure: `worldgen/structure/dungeon.json`

This holds the biome tag reference, the generation step, how the entrance blends into terrain, and the **natural spawns inside the dungeon**:

```json
"spawn_overrides": {
  "monster": {
    "bounding_box": "piece",
    "spawns": [
      { "type": "dungeons2:rat", "weight": 10, "minCount": 1, "maxCount": 3 }
    ]
  }
}
```

`spawn_overrides` **replaces** the biome's monster spawns inside the dungeon's pieces (its rooms and corridors, not the rock between them). That's why creepers never spawn inside: they're not on the list. Add or remove monsters here to change what spawns naturally. Spawners and boss rooms are separate; see [Mob Sets and Spawners](Mob-Sets-and-Spawners).

Note that `minCount`/`maxCount` here are vanilla's camelCase names, not Dungeons2's.

## Things to know

- Dungeons2 places its entrance at the surface and digs down from there, so a dungeon needs land above it. A biome tag can't make a dungeon generate under an ocean.
- Changing placement affects only chunks that haven't been generated yet.
- `/locate structure dungeons2:dungeon` finds the nearest dungeon.
