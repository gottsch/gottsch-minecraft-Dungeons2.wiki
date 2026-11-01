# Generation Config

`data/dungeons2/dungeons2/generation_config/default.json` holds the dungeon-wide knobs: the ones that are about the dungeon's geometry rather than its theme. Every field is optional and falls back to the built-in default. A value out of range fails the load; it is never quietly clamped.

The shipped file explains each field in its comment keys (`"//sink_offset"` and so on), and they're worth reading before you change anything. Those comment keys are the only extra keys the file accepts: anything else it doesn't recognise is a load error.

## The fields

| Field | Shipped | What it does |
|---|---|---|
| `corridor_width` | `3` | Corridor width in blocks, 1–3 |
| `floor_height` | `20` | How many blocks of the world one floor owns, from the bottom of its pits to the top of its tallest room |
| `gap_between_floors` | `2` | Solid rock between one floor and the next |
| `sink_offset` | `5` | How far the walking surface sits above the bottom of the floor: the depth a pit can be dug into |
| `floor_cells_per_room_template` | `520` | How often hand-built rooms are tried: one attempt per this many cells of floor. Lower means more hand-built rooms; `0` turns them off |
| `room_height_bands` | (see below) | How tall a generated room may be, by its size |

## The floor pitch: change it only on purpose

`floor_height + gap_between_floors` is the **floor-to-floor pitch** (22, shipped). It is the exact drop that every hand-built staircase, shaft and entrance has to span. Change it and every one of those templates is the wrong length: the stairs no longer reach the floor below.

So if you change either field, you also have to rebuild every transition and entrance template to the new pitch. The log reports a mismatch with `[D2-PITCH]` and `[D2-SPAN]` lines. Every other field in this file is safe to tune.

## Pits and headroom

`sink_offset` comes out of `floor_height`: a floor has `floor_height - sink_offset` blocks above its walking surface (15, shipped) and `sink_offset` below it for pits. Raising it gives deeper pits and takes the same amount from the ceiling. The file fails to load if a room height band asks for more headroom than is left.

A pit can never be deeper than `sink_offset`. See the [Pit Slot](Pit-Slot).

## Room heights: `room_height_bands`

A generated room's height is rolled from the first band its **longer side** fits:

```json
"room_height_bands": [
  { "max_long_side": 7,  "min_height": 6, "max_height": 10 },
  { "max_long_side": 11, "min_height": 5, "max_height": 9 },
  { "max_long_side": 15, "min_height": 5, "max_height": 8 },
  { "min_height": 5, "max_height": 7 }
]
```

The ceiling **falls** as the room grows, so a small room can be a tall shaft and a large hall stays low. The last band has no `max_long_side` and catches everything larger. Heights include the floor and ceiling rows, so a 5-high room has 3 open rows, which is just enough for a doorway.

Hand-built rooms aren't affected: they're as tall as they were built, up to the floor's headroom.

## Big rooms may not be bare: `featured_room_min_size`

A procedural room at least this big on its shorter side (walls included; shipped at `11`) must have something that shapes the space. If its scheme rolls no ceiling, pillars, platforms, pit or partition, the first of those with a treatment that fits is rolled again without its `none`, ceiling first.

- Floor and wall patterns, pots, props and hangings don't count.
- A hidden pit doesn't count, because a false floor looks like any floor. A flush ceiling doesn't count either: the ceiling must rise, hang or open.
- If what was rolled then builds nothing, like a refused partition or a pit with nowhere to dig, the room gets a ceiling anyway.

A bare small room is fine. To turn the rule off, raise the value past your largest room.

## Hand-built room frequency

`floor_cells_per_room_template` is a **density**, so a large floor gets more attempts than a small one and the hand-built share stays about the same at every dungeon size. Each attempt can fail (if the piece doesn't fit), so this sets attempts, not a count. As a rough guide, halving it roughly doubles the hand-built share, at the cost of slower generation: each attempt assembles the piece twice.

To make one particular template rarer or more common, use its weight in its template pool instead. See [Prefab Rooms and Templates](Prefab-Rooms-and-Templates).

## Mining Chest: `mining_config/default.json`

The Mining Chest's payout lives in its own file next to this one. It estimates how much ore each dungeon dug out of the rock, by depth band, and pays back a fraction (`payout_fraction`, 0.5 shipped), weighted toward deeper ore by `depth_bias`. Each entry in `ores` is one item over one band of world Y:

```json
{ "item": "minecraft:diamond", "per_thousand": 0.35, "min_y": -64, "max_y": -17, "max": 2 }
```

`per_thousand` is ore per 1000 blocks dug out within `min_y`..`max_y`, and `max` caps that entry's payout. An item may have several entries, and they add up: that's how diamond is richer deep than shallow. The shipped file's comments explain the rest.
