# Pit Slot

Digs **below** the floor: a sunken court, a spiked trap, a grated sump. The only slot that goes down.

```json
"pit": {
  "type": "dungeons2:centre",
  "config": { "size": 5, "depth": 1, "rim_block": "$stair", "rim_orient": "outward" }
}
```

## Pits need `sink_offset`

A pit is dug out of the floor's own budget below the walking surface, `sink_offset` in [Generation Config](Generation-Config#pits-and-headroom) (5, shipped). Depth is clamped to it without complaint, and **if `sink_offset` is 0, no pit is ever dug**. A pit can never break into the floor below.

## Shapes

| `type` | Digs | Walkable? |
|---|---|---|
| `dungeons2:centre` | A square court in the middle of the floor | Yes: one-block terraces |
| `dungeons2:inset` | The whole room sunk, leaving a walkway round the edge | Yes: terraces |
| `dungeons2:hazard` | A sheer shaft, optionally spiked. A trap | No |
| `dungeons2:false_floor` | A spiked shaft under a lid that looks like the floor and crumbles | No |
| `dungeons2:grate` | A sheer cavity under a grate you walk over: dry, water or lava | You walk over it |
| `dungeons2:hidden_moat` | A spiked ring under the floor round a secret room's pedestal | Until it's sprung |

## Courts: `centre` and `inset`

"A room with a pit in it" versus "a room with a sunken floor". Both step down one block at a time, so `depth` is a maximum: a court too small for that many steps stops at its middle.

| Field | `centre` | `inset` |
|---|---|---|
| `size` | Side of the court (default 3; keeps a walkable ring round it) | |
| `inset` | | Width of the walkway (default 1) |
| `depth` | How far it drops (default 2) | How far it drops (default 2) |
| `rim_block`, `rim_orient` | Stairs round the mouth | |

**Go shallow, with a rim.** `depth: 1` and a ring of stairs reads as a step; three deep reads as a hole. `rim_orient: outward` suits vanilla stairs, and DungeonBlocks trim wants `inward`.

**The sunken dais.** A `centre` court can stand something in its middle with `centre_block` (and `centre_properties`) or `centre_chest` (the [Chests Slot](Chests-Slot) shape, with `loot_tables` required). At `depth: 1`, the centrepiece's top is level with the room's floor. It costs no headroom, unlike a raised dais, so it suits small rooms. `size` must be odd.

## Traps

**`hazard`**: a sheer shaft. Any sheer pit two or more deep can't be climbed out of; the spikes make it dangerous.

| Field | Default | |
|---|---|---|
| `width` | `3` | Across |
| `depth` | `3` | 1–24 |
| `offset_x` / `offset_z` | `0` | Shift it off centre; a shaft in the middle of every room gives itself away |
| `spike_block`, `spike_properties`, `spike_probability` | none, `{}`, `0.35` | The spikes |
| `rim_block` | none | A visible ring round the mouth: the fair warning |

**Spikes only hurt pointing up:** `minecraft:pointed_dripstone` with `vertical_direction: up`, or `dungeonblocks:iron_spikes` with `facing: up`. Iron spikes also slow anything walking on them.

**`false_floor`**: `hazard`'s fields without `rim_block`, and `depth` of at least 2. **You don't author the lid.** Each lid cell is a crumbling copy of whatever the floor put there, so it matches a patterned floor. Crumbling floors exist for stone bricks (plain, mossy and cracked), cobblestone (plain and mossy), polished andesite, deepslate bricks and tiles, and mud bricks. If any lid cell is another block, the pit is left open instead. Leave the offsets at 0: a lid in the middle is where people walk. Rats can set it off too.

**`hidden_moat`**: `radius` (1–8, default 2), `depth` (default 3), and spikes. The floor is left as laid; when the pedestal's prize is taken, or the pedestal broken, the ring crumbles and drops. **It only works in a secret room** (see [Secret Slot](Secret-Slot)), it fires once, and it shrinks to fit the room.

## `grate`: a grated sump

```json
"pit": { "type": "dungeons2:grate", "config": {
  "grate_block": "dungeonblocks:dark_iron_grate", "size": 3, "depth": 3, "liquid": "water" } }
```

`grate_block` (required, something you can stand on and see through), `grate_properties`, `size` (3), `depth` (2–24), `liquid` (`none`, `water` or `lava`), `offset_x`/`offset_z`.

- **`water`** fills the cavity right up to the grate.
- **`lava`** sits one row below a dry grate and glows through it. The grate must have a full collision box to seal it, or a wooden room can catch fire.
- **`none`** keeps the grate dry.
- Use an odd `size`; an even one sits off centre.

## Corridor traps

Corridors get trench traps from the theme's `corridor.traps`, not from this slot. See [Themes](Themes-(Motifs)#corridors). They take the same `false_floor` and `hazard` kinds, with `length` instead of `width`.

## Watch for

**Don't put `pillars` or `platforms` in the same scheme as a pit.** Neither avoids the dug cells, so a column can hang over the hole. Pots, chests and spawners do avoid them.
