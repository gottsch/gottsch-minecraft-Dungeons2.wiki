# Chests Slot

A reward standing on the room's floor.

```json
"chests": {
  "min_count": 0,
  "max_count": 1,
  "mimic_chance": 0.02,
  "variants": [
    { "block": "minecraft:chest", "weight": 3 },
    { "block": "minecraft:barrel", "weight": 1 }
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `variants` | **required** | Weighted container blocks: chests, trapped chests, barrels |
| `min_count` / `max_count` | `0` / `1` | Rolled per room |
| `loot_tables` | the theme's depth table | Weighted `{ "loot_table": …, "weight": … }` |
| `mimic_chance` | `0` | Chance (0–1) each container is a [mimic](Loot-Tables#mimics) instead |

**The defaults are 0 to 1 on purpose.** A chest in every room stops being a find. If you want a guaranteed chest, say so with `min_count: 1`.

## Loot by depth

**Leave `loot_tables` out** and the chest takes the theme's `chest_loot_by_floor_index` table for its floor, so the same scheme pays better the deeper it appears. That's the normal case. Naming `loot_tables` pins the scheme to those tables at every depth. An empty list isn't the same as leaving it out. See [Loot Tables](Loot-Tables).

## Placement

Chests stand on the floor, away from doorways, and avoid columns, daises, pits and partitions. They're placed before props and pots, so those work round them.

## Related

- A chest **on a dais**: the [Platforms Slot](Platforms-Slot)'s `top_chest`.
- A chest **in a sunken court**: the [Pit Slot](Pit-Slot)'s `centre_chest`.
- A chest in a hand-built room: the `dungeons2:chest_marker`. See [Prefab Rooms and Templates](Prefab-Rooms-and-Templates#markers-for-contents).
- Don't use `top_block` or `centre_block` set to `minecraft:chest`: a chest placed that way is empty.
