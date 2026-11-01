# Floor Slot

The pattern laid into a room's walking surface. One pattern per option, or several layered with `composite`.

```json
"floor": {
  "type": "dungeons2:border",
  "config": {
    "inset": 2,
    "corner_block": "$inlay_alt",
    "edge_left_block": "$inlay",
    "edge_right_block": "$inlay"
  }
}
```

Like every slot, `floor` can be a weighted list of options instead (see [Room Schemes](Room-Schemes#one-slot-several-options)), and it takes the size and depth gates outside `config`.

## Types

Defaults are in brackets. **Block fields never have defaults.**

| `type` | Draws | Fields |
|---|---|---|
| `dungeons2:border` | A picture-frame ring, inset from the walls | `inset` (2), `corner_block`, `edge_left_block`, `edge_right_block` |
| `dungeons2:field` | A filled rectangle at and inside an inset: the panel a border frames | `block`, `inset` (2) |
| `dungeons2:checkerboard` | Alternating squares | `primary_block`, `secondary_block` |
| `dungeons2:diagonal` | Alternating bands at 45° | `primary_block`, `secondary_block`, `width` (2), `flipped` (false) |
| `dungeons2:speckle` | Random flecks of an accent | `secondary_block`, `primary_block` (optional), `probability` (0.05) |
| `dungeons2:cross` | A band through the centre on both axes | `primary_block`, `thickness` (1) |
| `dungeons2:spokes` | Lines radiating from the centre | `primary_block`, `spokes` (8) |
| `dungeons2:chevron` | A run of V's up the room | `block`, `spacing` (4), `slope` (1), `filled` (false) |
| `dungeons2:gradient` | Two materials blended from the walls to the middle | `edge_block`, `centre_block`, `edge_probability` (1.0), `centre_probability` (0.0), `hold_cells` (0) |
| `dungeons2:path` | A worn track between the room's doors | `path_block`, `width` (3), `centre_probability` (1.0), `edge_probability` (0.35), `routing` (`auto`) |
| `dungeons2:composite` | Several of the above layered | `generators` |
| `dungeons2:empty` | Nothing | |

A grate in the floor isn't a floor pattern: it needs a cavity underneath. Use the [Pit Slot](Pit-Slot)'s `dungeons2:grate`.

## Notes by type

**`border`**: `edge_left_block` and `edge_right_block` exist for blocks that come in mirrored halves, like the DungeonBlocks large bricks. For anything else, set both to the same block.

**`field`**: both `field` and `border` measure `inset` from the room's edge, so a field at the same inset as a border **covers** the border. To fill the panel a border at inset 2 frames, use a field at inset 3. An inset too big for the room draws nothing, so gate the option to the room sizes where it reads well.

**`speckle`**: with a `primary_block` it repaves the whole floor. **Without one**, it only places its accent cells, scattered over whatever is already there, which is how you weather a floor rather than pave it.

**`gradient`**: both probabilities are the chance of **`edge_block`**, at the wall and at the middle. So `centre_probability: 0.05` means a twentieth of the middle is still edge material. The blend runs from the walls inward and is scaled to the room's narrower side. `hold_cells` counts from the ring under the wall, so 2 is the smallest that shows as a band at the foot of the wall.

**`path`**: worn between the doors the room actually got. `routing` is `pairs` (every door to every other), `star` (every door to the middle) or `auto` (pairs up to three doors, star above). A room with one door, a dead end, gets no path.

**`chevron`**: the V's always point up the room's depth axis. An arm that runs off the floor is dropped rather than clipped, so a too-steep chevron loses the outer part of each V but keeps its shape.

**`diagonal` and `chevron`** start at each room's own corner, so neighbouring rooms don't share one striped field through the wall.

## Layering: `composite`

```json
"floor": {
  "type": "dungeons2:composite",
  "config": {
    "generators": [
      { "type": "dungeons2:checkerboard",
        "config": { "primary_block": "dungeonblocks:square_stone_brick", "secondary_block": "$inlay" } },
      { "type": "dungeons2:border",
        "config": { "inset": 2, "corner_block": "$inlay_alt", "edge_left_block": "$inlay", "edge_right_block": "$inlay" } }
    ]
  }
}
```

- **The first entry is the base** and fills every cell. Each later entry is drawn on top, in order.
- **Fills can only come first:** `checkerboard`, `diagonal`, `gradient`, and a `speckle` with a `primary_block`. Listed anywhere else, a fill is silently skipped.
- **Overlays go after:** `border`, `field`, `cross`, `spokes`, `chevron`, `path`, and a `speckle` without a `primary_block`.
- Gates and weights on nested entries do nothing; only the slot's own count.

Walls and ceilings have no `composite`: their patterns only touch the cells they draw, so layering them is just listing them.

## Examples from classic

A panelled floor, which only reads well in a big room:

```json
"floor": {
  "min_size": 11,
  "type": "dungeons2:composite",
  "config": { "generators": [
    { "type": "dungeons2:border", "config": { "inset": 2, "corner_block": "$inlay_alt", "edge_left_block": "$inlay", "edge_right_block": "$inlay" } },
    { "type": "dungeons2:field",  "config": { "block": "$inlay", "inset": 3 } }
  ] }
}
```

A floor the ground is reclaiming, with the one track boots keep clear:

```json
"floor": {
  "type": "dungeons2:composite",
  "config": { "generators": [
    { "type": "dungeons2:gradient", "config": { "edge_block": "minecraft:packed_mud", "centre_block": "minecraft:cobblestone", "edge_probability": 0.9, "centre_probability": 0.05, "hold_cells": 2 } },
    { "type": "dungeons2:path",     "config": { "path_block": "minecraft:dirt_path", "width": 3 } }
  ] }
}
```
