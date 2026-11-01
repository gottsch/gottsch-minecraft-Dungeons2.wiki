# Pots Slot

Breakable loot pots. These are DungeonBlocks **entities**, not blocks: they tip over, shatter and drop their loot.

```json
"pots": {
  "min_count": 1,
  "max_count": 3,
  "loot_table": "dungeons2:pots/classic",
  "variants": [
    { "entity": "dungeonblocks:stone_pot",       "weight": 2 },
    { "entity": "dungeonblocks:squat_stone_pot", "weight": 2 },
    { "entity": "dungeonblocks:thin_stone_pot",  "weight": 1 }
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `min_count` | `1` | Fewest pots |
| `max_count` | `3` | Most pots. Below `min_count`, it's raised to match |
| `loot_table` | **required** | What they drop. Must be an **entity** loot table (`"type": "minecraft:entity"`) |
| `variants` | **required** | Weighted pot entity types |

## Where they go

- On interior floor cells **touching a wall**, never out in the middle of the room.
- Never just inside a doorway.
- One per cell, each turned at random.
- The count is rolled, then capped at how many eligible cells the room has. Columns and other content take cells first, and pots move around them.

## Contents

A pot's contents are decided when the dungeon generates, like a structure chest's. **A pot with no loot table shatters into nothing**, which is why the field is required here.

## Pot entities

DungeonBlocks has terracotta pots (`pot`, `squat_clay_pot`, `thin_clay_pot`), stone pots (`stone_pot`, `squat_stone_pot`, `thin_stone_pot`) and red and blue ones (`red_pot`, `blue_pot` and their `squat_`/`thin_` versions). Potion bottles (`big_red_potion`, `red_flask` and so on) are pots too, and can carry a lingering effect, but only through a hand-built room's pot marker. See [Prefab Rooms and Templates](Prefab-Rooms-and-Templates#markers-for-contents).

## Don't

Don't pair pots with a **projecting** wall course at the bottom row (`anchor: bottom`, `offset: 0`, `projection` 1 or more). It occupies exactly the cells pots stand in.
