# Tombs Slot

Sealed sarcophagi and coffins: two-block DungeonBlocks tombs, placed like beds. The first time one is opened, it makes **one roll**: spill its loot, raise its guardian, or hold nothing. After that it's empty for good.

```json
"tombs": {
  "min_count": 2,
  "max_count": 4,
  "variants": [ { "block": "$sarcophagus" } ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `variants` | **required** | Weighted tomb blocks. Use `$sarcophagus`, so each depth gets its own: spruce coffins in classic's mud band, deepslate at the bottom |
| `min_count` / `max_count` | `0` / `1` | Rolled per room |
| `loot_tables` | from the depth table | Weighted **chest** loot tables; one drawn per tomb |
| `guardians` | from the depth table | Weighted `{ "entity": …, "weight": … }`; one drawn per tomb |
| `loot_weight` / `guardian_weight` / `empty_weight` | from the depth table | The odds of the one roll |

Each content field **inherits separately** from the theme's `tomb_contents_by_floor_index`, so most schemes only say how many and which block. A crypt can restate just the weights and keep the floor's grave goods.

## The odds

`loot_weight : guardian_weight : empty_weight`. So `3 : 2 : 5` gives 30% loot, 20% guardian and 50% nothing. The table and the mob are chosen when the dungeon generates; which of the three happens is rolled when the tomb is opened, so reloading before opening re-rolls it.

To keep a tomb from paying loot, set `loot_weight: 0`. An empty `loot_tables` or `guardians` list is a load error, and a tomb that could never release anything isn't placed at all.

## The depth table

Beside `schemes` in the theme, in the same shape as `chest_loot_by_floor_index`:

```json
"tomb_contents_by_floor_index": [
  { "min_floor_index": 0,
    "loot_tables": [ { "loot_table": "dungeons2:chests/classic_tomb_shallow" } ],
    "guardians": [ { "entity": "minecraft:zombie", "weight": 4 },
                   { "entity": "dungeons2:grave_zombie", "weight": 3 } ],
    "loot_weight": 3, "guardian_weight": 2, "empty_weight": 5 }
]
```

Floor 0 must be covered, and no two bands may start on the same floor.

## Placement

Head against a wall, foot pointing into the room, in rows along the walls. No two tombs touch, so every lid can be reached and a guardian has room to stand. Never in a doorway's approach or a pit. A room that can't fit the count gets fewer.

## Guardians

A guardian is an ordinary mob, scaled by its floor's Enemy Echelons difficulty like a spawner's. **Keep bosses out of `guardians`**: a boss is never scaled and is tuned for one fight.

In a hand-built room, use the `dungeons2:sarcophagus_marker`. See [Prefab Rooms and Templates](Prefab-Rooms-and-Templates#markers-for-contents).
