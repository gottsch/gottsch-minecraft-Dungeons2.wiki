# Ceiling Slot

An **ordered list** of patterns, drawn in sequence: the broad treatment first, accents after.

```json
"ceiling": {
  "patterns": [
    { "type": "dungeons2:coffers", "projection": 1, "config": { "block": "$inlay", "spacing": 3 } },
    { "type": "dungeons2:centre", "min_size": 11, "config": { "block": "$ornament", "size": 1 } }
  ]
}
```

Each entry can carry its own gates, as the boss above does, so a lattice can go on every ceiling and the boss only in big rooms.

## Pattern types

Every type takes `block` (**required**), `properties`, and, outside `config`, `projection` (0) and `rise` (0).

| `type` | Draws | Its own fields |
|---|---|---|
| `dungeons2:coffers` | A lattice of ribs dividing the ceiling into panels | `spacing` (3) |
| `dungeons2:border` | A ring following the walls, like a soffit | `inset` (0), `corner_block`, `alternate_block`, `orient` |
| `dungeons2:centre` | A square boss in the middle | `size` (1) |
| `dungeons2:joists` | Parallel beams across the room | `spacing` (3), `bracket_block`, `orient` |
| `dungeons2:field` | A filled area at and inside `inset` | `inset` (0) |
| `dungeons2:checkerboard`, `cross`, `diagonal`, `spokes` | The floor shapes, lined up with the floor below | as on the floor, plus `inset` |
| `dungeons2:vaulted` | A stepped vault rising **above** the ceiling | `steps` (3), `step_height` (1), `step_inset` (1), `springing_block`, `crown_block`, `orient` |
| `dungeons2:oculus` | A lit shaft with a grate over the middle of the room | `cap_block`, `grate_block`, `size` (3), `depth` (2) |

The ceiling covers the interior only (the wall tops are the outer ring), so its area is `(width − 2) × (depth − 2)`. Coffers want about a 7×7 interior before they read as panels.

## `projection`: hanging below the ceiling

`"projection": 1` hangs a pattern one block below the ceiling. For coffers, that turns a flat pattern into real ribs with recessed panels between them. It costs a row of headroom, so gate it (`min_height: 7`) and keep a flush version for low rooms. Where hanging ribs meet a projecting cornice, the ribs win.

## `orient` and `properties`

`properties` applies to everything the pattern places, including its `corner_block`. **`orient`** turns a directional block to face off the ring, and only `border`, `joists` and `vaulted` take it:

| Value | The block's solid side |
|---|---|
| `none` | Nothing. For full cubes |
| `outward` | Toward the wall, like a springing |
| `inward` | Toward the middle, like an inverted cove |

DungeonBlocks trim faces the opposite way to vanilla stairs, so it wants the opposite value. `orient` on a type that doesn't take it is a load error.

For a floor-style large-brick frame on the ceiling, use `block: $plinth_left`, `alternate_block: $plinth_right` and `orient: outward`.

## `joists`: beams

```json
{ "type": "dungeons2:joists", "projection": 1, "config": {
    "block": "minecraft:spruce_log", "bracket_block": "$joist_bracket",
    "orient": "inward", "spacing": 3 } }
```

- Beams always span the room's **shorter** side. A log is laid along its run automatically, so don't write `axis`.
- `bracket_block` hangs **under** each end of a beam, one row lower, so a bracketed beam costs two rows of headroom. Classic gates its joisted hall at `min_height: 7`.
- A corbel bracket wants `orient: inward`.
- Beams needn't be timber. Spruce is the timber classic weathers; a beam in another wood won't age unless you add rules for it in your [weathering list](Weathering-and-Processors), using `dungeons2:aging`, never `minecraft:rule`.

## Vaults

**A rising vault (`vaulted`)** climbs into the rock above the room, so the room gains height instead of losing it:

```json
{ "type": "dungeons2:vaulted", "config": {
    "block": "$base", "springing_block": "$ornament", "steps": 3 } }
```

- `steps × step_height` may be at most 6. `step_inset` 2 gives a shallower dome, for big rooms.
- `springing_block` is a ring in the old ceiling plane at the vault's lip. **Use a solid block, not stairs**: from below, only a stair's flat underside shows.
- `crown_block` is the whole top panel.
- It needs no `min_height`, but does want a `min_size`, since a dome over a 5×5 interior isn't a dome.
- Each step shrinks to fit the room and the floor's spare headroom, so the same vault serves any room, just shallower in some.

**A hanging vault** is rings of `border` stepping down toward the walls:

```json
"ceiling": { "patterns": [
  { "type": "dungeons2:border", "projection": 2,
    "config": { "block": "$stair", "inset": 0, "orient": "outward", "properties": { "half": "top" } } },
  { "type": "dungeons2:border", "projection": 1,
    "config": { "block": "$base", "inset": 0 } },
  { "type": "dungeons2:border", "projection": 1,
    "config": { "block": "$stair", "inset": 1, "orient": "outward", "properties": { "half": "top" } } }
] }
```

- **Don't leave out the middle ring.** Patterns only write what they mark, so without the plain fill ring the vault has a one-block void running round above its lowest step.
- Corners mitre themselves.
- It costs one row per step. Two steps needs `min_height: 7`.
- Pair it with a **flush** wall course; a projecting cornice is drawn over by the ceiling.
- **Overhead, check what a block weathers into.** A block that ages to gravel will drop it on players. Stone brick stairs are safe.

You can also hand-stack `field` entries at rising `inset` and `rise` for an irregular vault. List them lowest first.

## `oculus`: a lit shaft

```json
{ "type": "dungeons2:oculus", "config": {
    "cap_block": "minecraft:glowstone", "grate_block": "dungeonblocks:dark_iron_grate",
    "size": 3, "depth": 3 } }
```

A shaft rising over the middle of the room, with a lamp at the top hidden behind a grate. It's lit by something someone installed, not by daylight. `grate_block` must let light through. `depth` is 2–6. Like the rising vault, it shrinks to fit the headroom available. Pair it with a central dais: both are centred, so they line up.
