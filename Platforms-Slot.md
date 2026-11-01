# Platforms Slot

Raised **daises** on the floor, with something standing on top: a brazier, a chest, an urn.

```json
"platforms": {
  "patterns": [
    {
      "type": "dais",
      "layout": "dungeons2:centre",
      "block": "$base",
      "stair_block": "$stair",
      "centre_block": "$ornament",
      "top_block": "dungeonblocks:brazier_block",
      "top_properties": { "fire": "embers" },
      "size": 3,
      "orient": "inward",
      "config": { "inset": 1 }
    }
  ]
}
```

```
B s B      B  block: corners and fill, one row above the floor
s C s      s  stair_block: the steps up
B s B      C  centre_block, with top_block standing on it
```

## Fields

| Field | Default | Meaning |
|---|---|---|
| `layout` | `dungeons2:centre` | Where the daises go: the [pillar](Pillars-Slot) layouts (`centre`, `grid`, `quartet`, `colonnade`) plus `corners` |
| `block` | **required** | The dais |
| `stair_block` | | The steps on each side. The corners stay solid |
| `centre_block` | | The middle cell |
| `size` | | **Odd** (an even dais has no centre). `1` is a single plinth |
| `orient` | `inward` | Which way the steps face. DungeonBlocks trim wants `outward` |
| `config.inset` | `1` | Clearance from the walls |

`corners` puts one dais in each corner and leaves the middle open. Use `size: 1` there, to *mark* the corners rather than pave them.

## Sizing

A dais only reads as a focal point with floor left around it. A 3×3 dais needs a room at least **9 wide** (`min_size: 9`); in a 7-wide room it fills over a third of the floor. Four full corner daises are almost always too much below 15 wide.

## Rules

- It's built **on top of** the finished floor, so it sits over a decorated floor. It's always one block high.
- A dais that wouldn't fit, or that touches a doorway's approach, is **skipped whole**.
- Pots move around it. Columns are placed first, and the dais is built around them, or skipped if a column is in its footprint.

## On top: `top_block`, `top_chest`, `top_props`

| Key | Places | Where |
|---|---|---|
| `top_block` | One block, with `top_properties` | The centre |
| `top_chest` | A real chest with loot | The centre |
| `top_props` | Pots | Any free full cell on the dais, never on a step |

`top_block` and `top_chest` both use the centre, so writing both is a load error. **Use `top_chest` for a chest, not `top_block: minecraft:chest`**: that places an empty chest. `top_chest` takes the [Chests Slot](Chests-Slot)'s shape, but its `loot_tables` is **required**:

```json
"top_chest": {
  "min_count": 0, "max_count": 1,
  "loot_tables": [ { "loot_table": "dungeons2:chests/classic_shallow", "weight": 3 } ],
  "variants": [ { "block": "minecraft:chest", "weight": 1 } ]
}
```

`top_props` takes the [Pots Slot](Pots-Slot)'s shape. Pots on a dais need this key: the `pots` slot places at floor level, inside the dais.

## Braziers and light

`dungeonblocks:brazier_block` has a `fire` property:

| `fire` | Light | Monsters still spawn in the room? |
|---|---|---|
| `none` | 0 | Yes |
| **`embers`** | 3 | Mostly. **What classic uses** |
| `soul` | 10 | Almost nowhere |
| `lit` | 15 | No |

Monsters need complete darkness, and the dungeon's rooms are small, so anything brighter than `embers` makes a whole room safe. Use `lit` or `soul` on purpose, for a rare safe room. The default is `none`, so a misspelt value leaves the brazier dark.
