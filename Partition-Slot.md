# Partition Slot

A **wall inside the room**: iron bars fencing off a corner make a cell, and a run across the middle makes a guard room you pass through. The only slot that changes where a player can walk.

```json
"partition": {
  "type": "dungeons2:corner",
  "block": "minecraft:iron_bars",
  "gap_block": "$door_block",
  "height": 3,
  "config": { "width": 3, "depth": 3, "corner": "any" }
}
```

| Field | Default | Meaning |
|---|---|---|
| `type` | **required** | `dungeons2:corner`, `dungeons2:strip` or `dungeons2:arcade` |
| `block` | **required** | What the run is made of |
| `gap_block` | open | What hangs in the way through. Leave it out for an open doorway |
| `height` | `8` | How tall the run stands, 1–8, clamped to the room. The default reaches the ceiling |

## Shapes

**`dungeons2:corner`**: an L of two runs fencing off a rectangle in one corner.

- `width` / `depth` (3): the size of the fenced-off area, not of the run.
- `corner` (`any`): `north_west`, `north_east`, `south_west`, `south_east`, or `any` to roll one.

A cell too big for the room, with no space left on the far side, draws nothing.

**`dungeons2:strip`**: one straight run, wall to wall.

- `axis` (`any`): `x`, `z`, or `any`.
- `offset` (the middle): which row it sits on. Moved in from the wall if needed, never refused.

**`dungeons2:arcade`**: a wall from wall to wall, built as a run of corbelled arches. `block` is the piers and everything above the arches.

- `axis` (`any`): `x`, `z`, or `any`.
- `opening_width` (5, 1–15), `pier_width` (1, 1–8), `opening_height` (3, 2–6): the clear rows under the first corbel.
- `corbel_steps` (2, 0–4): how many courses step each opening in. `opening_width` must be at least `2 * corbel_steps + 1`.
- `base_block`, `corbel_block`, `keystone_block`: the foot of each pier, the corbel courses, and the block closing the opening. Each falls back to `block`. A stair works as a corbel: it's written upside down, facing the pier it springs from.

An arcade always reaches the ceiling, and its openings are the way through. So `gap_block`, or a `height` below the default, is a load error. Gate it on height: the default arches need six rows, and classic uses `min_height: 8`.

## The way through

Every partition has one gap. `gap_block` hangs a door, gate or grate in it, with both halves set correctly. **Use a door a player can open**: an iron door needs redstone, which makes the cell unreachable. Classic uses its wooden dungeon door, via the `$door_block` role.

## All or nothing

A partition draws **nothing** rather than leaving a hole in itself if it would cross the cell just inside a doorway, if a doorway would open straight into the enclosure, if any cell it needs is taken (trim, pit, column, dais), or if the room is too small. Everything placed after it avoids its cells, though content can end up inside the enclosure, which is rather the point.

## Sizing

Gate it: a cage is most of a small room. Classic's `gaol` gates the scheme at `min_size: 9`, and the corner option again at 11, so smaller rooms fall back to the strip:

```json
"partition": [
  { "weight": 3, "min_size": 11, "type": "dungeons2:corner",
    "block": "minecraft:iron_bars", "gap_block": "$door_block",
    "config": { "width": 3, "depth": 3 } },
  { "weight": 2, "type": "dungeons2:strip",
    "block": "minecraft:iron_bars", "gap_block": "$door_block" }
]
```

There's no `none` option here because a gaol without a partition is just a hall. Add a `none` whenever the partition is a garnish rather than the point of the room.
