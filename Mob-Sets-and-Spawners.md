# Mob Sets and Spawners

A dungeon's monsters come from three places:

| Source | Set by | See |
|---|---|---|
| **Natural spawning** in the rooms and corridors | `worldgen/structure/dungeon.json`'s `spawn_overrides` | [Placement](Placement#the-structure-worldgenstructuredungeonjson) |
| **Spawners** in rooms | mob sets, chosen by depth or named by a template | this page |
| **Tomb guardians** and **growth** (Shrieker, Violet Fungus) | `tomb_contents_by_floor_index` and the weathering lists | [Tombs Slot](Tombs-Slot), [Weathering](Weathering-and-Processors#decoration) |

## A mob set

`data/<namespace>/mob_sets/<name>.json`:

```json
{
  "id": "dungeons2:classic_vermin",
  "category": "classic",
  "count": { "min": 2, "max": 4 },
  "mobs": [
    { "id": "dungeons2:rat", "weight": 10 },
    { "id": "dungeons2:giant_rat", "weight": 3 }
  ]
}
```

- **`count`** is how many mobs a spawner releases from this set. It's the set that decides crowd size, not the spawner.
- **`mobs`** is a weighted list of entity ids, vanilla or modded. `minecraft:empty` is a valid entry and means "nothing this roll".
- Mob sets are loaded by GottschCore, and a set with the same `id` in a later datapack replaces the earlier one.
- A spawner naming a set that doesn't exist spawns nothing, and nothing warns you. Check your ids.

### The shipped sets

| Set | Monsters |
|---|---|
| `classic_vermin` | rat, giant rat |
| `classic_bones` | skeleton warrior, bloody bones, winged skeleton |
| `classic_elemental_bones` | electric, acid, tainted and iron skeletons |
| `classic_fire_bones` | magma and burning skeletons |
| `classic_undead` | grave zombie, ghoul, bloater |
| `classic_lesser_ooze` / `classic_ooze` | gray ooze, ochre jelly, slime / plus black pudding, gelatinous cube |
| `classic_guardians` | animated armor, margoyle, animated weapon |
| `classic_warband` | orc, orc shaman |
| `classic_ranged` | winged skeleton, skeleton |
| `classic_water` | alligator gar |
| `classic_vanilla` | zombie, skeleton, cave spider, silverfish, slime |
| `gargoyles` | gargoyle, margoyle |
| `<size>_dungeon_boss` | the bosses for each dungeon size |
| `<size>_dungeon_escort` / `_escort_ranged` | each size's boss escort |

## Monsters by depth

A theme's `mob_sets_by_floor_index` chooses which sets generated rooms' spawners draw from, by depth:

```json
"mob_sets_by_floor_index": [
  { "min_floor_index": 0,
    "mob_sets": [ { "mob_set": "dungeons2:classic_vermin", "weight": 6 },
                  { "mob_set": "dungeons2:classic_bones",  "weight": 4 } ],
    "difficulty": 0 },
  { "min_floor_index": 2,
    "mob_sets": [ ... ],
    "bonus_mobs": 1,
    "difficulty": 1 }
]
```

- Each floor uses the band with the highest `min_floor_index` at or above it. Floor 0 must be covered, and the deepest floor any dungeon reaches is index 4.
- **`bonus_mobs`** adds to every set's `count` on those floors.
- **`difficulty`** is the Enemy Echelons step for those floors, used only when Enemy Echelons API is installed. The size of a step is the theme's `echelon` block. See [Themes](Themes-(Motifs)#monster-scaling-echelonjson).
- The table is replaced whole by a later file; it never merges.
- A stratum can't override it. It belongs to the theme.

## Spawners in generated rooms

A room scheme's `spawners` slot places them. See the [Spawners Slot](Spawners-Slot).

## Spawners in hand-built rooms: the marker

Place a **`dungeons2:spawner_marker`** block on a floor cell (`/give @s dungeons2:spawner_marker`, or the Functional Blocks tab). It looks like a spawner while you author. When the room generates, the `dungeons2:spawner` processor turns it into an **invisible** spawner that releases its mobs once, when a player first comes within `proximity` blocks, then removes itself.

The defaults come from the processor entry in the room's processor list:

```json
{ "processor_type": "dungeons2:spawner",
  "mob_set": "dungeons2:classic_vermin",
  "marker_block": "dungeons2:spawner_marker",
  "proximity": 12.0 }
```

One marker can override them with block-entity NBT. **Marker NBT is camelCase:**

```
/data merge block ~ ~ ~ {mobSetName:"dungeons2:classic_undead",proximity:8.0d,probability:0.5f}
```

| Key | Meaning |
|---|---|
| `mobSetName` | Which set to draw |
| `proximity` | Trigger distance in blocks |
| `minMobs` / `maxMobs` | Override the set's `count` |
| `probability` | Chance (0–1) the marker becomes a spawner at all |
| `type` | `"proximity"` (the default, invisible, fires once) or `"vanilla"` (a vanilla spawner cage) |
| `ignoreLight` | `1b` makes a vanilla cage spawn at any light level, `0b` keeps it needing darkness. Leave it out to use the processor's `ignore_light` (default `false`) |
| `floorIndex` + `motif` | The Enemy Echelons depth for its mobs. Both or neither |

**Don't place `dungeons2:mob_set_spawner` directly.** It fires the moment you come near and removes itself, so it seems to vanish. Always use the marker.

## Boss rooms: roles, not names

In a boss room template, mark spawners by **role** and let the dungeon's size decide the monsters:

| Key | Role |
|---|---|
| `boss:1b` | The boss |
| `escort:1b` | Melee escort |
| `ranged_escort:1b` | Ranged escort. **Snake_case, unlike every other marker key** |

The boss room's processor list maps each role to a set (`boss_mob_set`, `escort_mob_set` and `ranged_escort_mob_set` on its `dungeons2:spawner` entry), and the size-tiered `end_rooms` pools pick the list. So one boss room template works for every dungeon size. Never name a boss set on the marker itself.

Bosses are drawn when the dungeon is planned, so the dungeon knows its boss before anything is built. That's how counter-items end up in the right dungeons. Bosses are never scaled by Enemy Echelons, and they don't despawn.
