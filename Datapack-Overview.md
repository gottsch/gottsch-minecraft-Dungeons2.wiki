# Datapack Overview

> **Spoiler warning.** The author pages describe the dungeon as it really is: which boss goes with which size, what's in every chest, where the traps are.

Almost everything about a Dungeons2 dungeon is datapack content: where it generates, what it's built from, how its rooms are dressed, how it ages, what lives in it and what it pays out. You change it the same way you'd change any vanilla structure, with a datapack.

The examples on these pages come from the shipped **classic** theme, which is the best reference there is: every file named here is in the mod jar under `data/dungeons2/`.

## The map

```
data/dungeons2/
  dungeons2/
    generation_config/default.json     dungeon-wide knobs: corridor width, floor pitch, room heights
    mining_config/default.json         the Mining Chest's payout table
    motif_config/classic/              the classic theme (a folder; every file in it is merged)
      base.json                        materials, palette, corridors, doors, loot and monsters by depth
      schemes.json                     room schemes: how rooms are dressed
      strata.json                      what changes with depth
      echelon.json                     monster scaling with depth (Enemy Echelons API)
  mob_sets/*.json                      weighted groups of monsters a spawner draws from
  loot_tables/chests|pots|pedestals|blocks/
  structures/                          hand-built pieces (.nbt): rooms, transitions, entrance, boss rooms
  worldgen/
    structure/dungeon.json             the structure itself, and its natural spawns
    structure_set/dungeons.json        how often dungeons appear
    template_pool/                     which hand-built pieces may be used where
    processor_list/                    weathering: how each piece ages
  tags/worldgen/biome/has_structure/dungeon.json    where dungeons may appear
```

The doubled `dungeons2/dungeons2/` isn't a typo. The first is the datapack namespace, and the second belongs to the mod that defined the registry. Every mod-added datapack registry looks like that.

## Three ways to change something

**Replace a file.** Put a file at the same path in your own datapack, and it replaces the shipped one, exactly as for vanilla. This works for everything except `motif_config`.

**Add to a theme.** A theme is a folder, and every file in it is read and merged, including files from other datapacks: matching is on the folder name, not the namespace. So `data/mypack/dungeons2/motif_config/classic/extra_schemes.json` is merged into `classic`. See [Themes (Motifs)](Themes-(Motifs)) for exactly how.

**Override one scheme.** A room scheme that reuses a shipped scheme's `name` replaces it in place. This three-line file makes the plainest rooms rarer without touching anything else:

```json
{ "schemes": [ { "name": "plain", "weight": 3 } ] }
```

## Conventions

- **Field names are `snake_case`** in every JSON file: `min_floor_index`, `spike_block`, `alternate_floor`. (Structure-block marker NBT, inside `.nbt` files, uses camelCase. See [Prefab Rooms and Templates](Prefab-Rooms-and-Templates).)
- **Theme files may contain `//` comments.** The shipped ones are full of them, and they're worth reading.
- **Floor index 0 is the entrance floor**, counting downward. It is not a world Y.
- **Sizes include the walls.** A 9×9 room has a 7×7 interior.

## Typos fail loudly

Dungeons2's own files are checked strictly when the pack loads. A misspelled field, a value out of range or a block id that doesn't exist is reported in the log, naming the file, the field and what you probably meant. Nothing is silently ignored. See [Errors and Validation](Errors-and-Validation), and keep the log open while you work.

## A quick way to see your changes

`/d2-generate` builds a dungeon in front of you through the real world-generation path. See [Authoring Commands](Authoring-Commands). Use `/reload` after editing a datapack, then generate again in fresh chunks.
