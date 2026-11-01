# Props Slot

The room's furniture: barrels, crates, a cauldron, a brazier, an anvil. **Blocks, with no loot**: what makes a room look used.

```json
"props": {
  "min_count": 0,
  "max_count": 2,
  "placement": "against_wall",
  "variants": [
    { "block": "minecraft:barrel",   "weight": 3, "oriented": false },
    { "block": "minecraft:cauldron", "weight": 1 }
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `min_count` | `1` | Fewest props |
| `max_count` | `2` | Most props |
| `placement` | `against_wall` | Where they may stand (below) |
| `variants` | **required** | Weighted prop blocks |
| `oriented` | `true` | Per variant: turn the prop to face away from its wall |
| `mimic_chance` | `0` | Chance (0–1) a container prop is a mimic instead |

## Placements

| `placement` | Where | For |
|---|---|---|
| `against_wall` | Any interior cell touching a wall | Barrels, crates, bookshelves |
| `corner` | The four interior corners only | The one deliberate object: an anvil, a cage |
| `free` | Anywhere in the interior | Things that stand out in a big hall |
| `flanking_door` | The two cells beside each doorway | Braziers marking the way in |

Every placement avoids the cell just inside a doorway, and cells already taken by trim, columns, daises, pits, spawners and chests. **A placement is a set of cells, not a preference.** `corner` in a room whose corners are all taken places nothing, and `flanking_door` in a one-door room gives a pair, never four.

## `oriented`, and barrels

An oriented prop faces away from its wall, so a furnace looks at the room. Blocks with no `facing` ignore it. **A barrel is the exception**: it normally stands upright (`facing: up`), and orienting it lays it on its side. Write `oriented: false` for an upright barrel.

## Lootable containers

A variant can take a `loot_table`, like classic's barrels: `{ "block": "minecraft:barrel", "weight": 3, "oriented": false, "loot_table": "dungeons2:barrels/classic" }`. A variant can't have both `loot_table` and `rack`: that's a load error.

`mimic_chance` swaps a container prop for a barrel or chest mimic at generation.

## Weapon racks

A variant whose block is a weapon rack takes a `rack`, which fills its slots when the room generates:

```json
{ "block": "dungeonblocks:weapon_rack", "weight": 1,
  "rack": { "loot_table": "dungeons2:racks/classic_common",
            "fine_loot_table": "dungeons2:racks/classic_fine", "fine_chance": 0.1 } }
```

- `loot_table` is **required**, and is rolled for each slot.
- `fine_loot_table` and `fine_chance` (default 0) give a rack the chance of one better weapon. A rack never holds more than one.
- Weapon quality is set in the loot table, with `set_damage` and `enchant_with_levels`.
- An item the rack can't hold leaves that slot empty, and a table that doesn't exist is reported once in the log.

## Barrels or braziers: options

A hall wants furniture or braziers, not both. Make them options, with an explicit `none`:

```json
"props": [
  { "weight": 3, "min_count": 0, "max_count": 2, "placement": "against_wall",
    "variants": [ { "block": "minecraft:barrel", "weight": 3, "oriented": false },
                  { "block": "minecraft:cauldron", "weight": 1 } ] },
  { "weight": 2, "min_size": 9, "min_count": 1, "max_count": 2, "placement": "flanking_door",
    "variants": [ { "block": "dungeonblocks:brazier_block", "weight": 1, "oriented": false } ] },
  { "weight": 3, "none": true }
]
```

Gate `corner` and `flanking_door` by room size: two braziers by the door of a small room makes it a shrine, not a hall.
