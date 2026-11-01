# Wall Slot

Trim and treatments on a room's four walls. A `wall` slot holds an ordered `patterns` list, and the patterns **compose**: each is drawn over the ones before it.

```json
"wall": {
  "patterns": [
    { "type": "dungeons2:courses", "config": { "courses": [
      { "block": "$plinth_left", "alternate_block": "$plinth_right", "alternate": "strict" },
      { "block": "$stair", "anchor": "top", "projection": 1, "orient": "toward_wall",
        "properties": { "half": "top" }, "min_height": 6 }
    ] } }
  ]
}
```

That's classic's `plain` wall: a large-brick plinth on every wall, plus a cornice where there's room for one.

## Pattern types

| `type` | Draws |
|---|---|
| `dungeons2:courses` | Horizontal bands round all four walls: plinth, skirting, chair rail, string course, cornice |
| `dungeons2:pilasters` | Evenly spaced vertical strips, a rhythm of bays |
| `dungeons2:end_pilasters` | One strip at each end of every wall. With `pilasters`, a paired corner pier |
| `dungeons2:panels` | Rectangular fields between the strips |
| `dungeons2:gradient` | Two materials mixed with height, like a half-buried wall. **Fills every cell** |
| `dungeons2:diamond` | A row of lozenges, outlined or filled |
| `dungeons2:arcade` | A blind arcade: arch outlines against the wall |
| `dungeons2:door_jambs` | A frame round every doorway on the wall |

## The wall's height

A wall has `room height − 2` usable rows, so 3 to 8. Rows 0 and 1 are the doorway and row 2 is its lintel, so in a 5-high room every row is already spoken for. Patterns that need height (`diamond`, `arcade`, `panels`) **draw nothing** on a wall too short for them, rather than a clipped version. Give their scheme a `min_height`.

## `courses`

| Field | Default | Meaning |
|---|---|---|
| `block` | **required** | The band's block |
| `alternate_block` | `block` | Mixed into the band |
| `alternate` | `random` | `random` mixes cell by cell; `strict` alternates every other cell |
| `corner_block` | `block` | A different block on the room's four corners (a quoin) |
| `anchor` | `bottom` | Which edge `offset` counts from: `bottom` or `top` |
| `offset` | `0` | Rows from the anchor |
| `projection` | `0` | How far the band stands out into the room, 0–2 |
| `orient` | `none` | Which way a directional block faces: `toward_wall` or `toward_room` |
| `properties` | `{}` | Blockstate properties, all values as strings |

Each course can carry its own size gates (`min_height` and so on), so one wall can have a plinth everywhere and a cornice only where there's headroom.

**`offset` moves a band up and down the wall; `projection` moves it out from the wall.** They're independent:

- a **plinth** is `bottom` / 0;
- a **chair rail** is `bottom` / 2 with `projection: 1`;
- a **cornice** is `top` / 0 with `projection: 1`, `orient: toward_wall`, `half: top`.

**Projecting trim** stands in the room rather than replacing wall blocks. You write the intent with `orient`, and each wall turns it correctly. It's skipped across doorways, and corners are handled for you.

**Mirrored halves need `strict`.** A pair like `left_large_stone_brick` / `right_large_stone_brick` mixed at random puts two lefts side by side, and they stop reading as whole bricks. `strict` restarts on each wall, so an odd-length wall shows a seam at the corner.

A course whose row falls off the wall is dropped. When two courses land on the same row, the later one wins.

**Don't project a course at `bottom` / 0 in a scheme that also has `pots`.** It occupies the cells pots stand in.

## `pilasters` and `end_pilasters`

```json
{ "type": "dungeons2:pilasters", "config": {
    "block": "$shaft", "base_block": "$footing", "cap_block": "$footing",
    "base_properties": { "base": "up" }, "cap_properties": { "base": "down" },
    "spacing": 4, "projection": 1 } }
```

- `base_block` and `cap_block` dress the bottom and top rows. They default to `block`.
- **DungeonBlocks pillar bases read backwards:** the floor end wants `base: up` and the capital wants `base: down`.
- `spacing` is a stride, laid out **symmetric about each wall's centre**, so all four walls match. Strips never land on a corner.
- A projecting pilaster that would stand in a doorway is **dropped whole**, not cut off above the door.
- `end_pilasters` takes `inset` (default 0) instead of `spacing`: one strip at each end of each wall, moved in by `inset`. List it with `pilasters` for a clustered corner pier.

## `panels`

`block`, `width` (3), `spacing` (4), `inset` (0, rows left plain above and below), `projection`.

It draws the field, not the frame. Frame it with `courses` and `pilasters` in the same list. A field is solid, so **list it early**: anything after it draws over it, and anything before it is erased. A flush panel in a block close to the wall's is invisible.

## `gradient`

```json
{ "type": "dungeons2:gradient", "config": {
    "bottom_block": "minecraft:mud_bricks", "top_block": "minecraft:cobblestone",
    "bottom_probability": 0.9, "top_probability": 0.05, "hold_rows": 2 } }
```

Both probabilities are the chance of **`bottom_block`**, on the lowest and highest rows. The boundary wanders column by column, which is what makes it read as a wall the ground is swallowing rather than as two courses. `hold_rows` keeps the foot solid before the blend starts; 2 is what looks right. **It fills every cell, so list it first.**

## `diamond`

`block`, `size` (2: cells from centre to tip), `spacing` (6: between centres; less than `2 × size + 1` overlaps into a lattice), `filled` (false), `properties`. Size 2 needs 5 rows of wall, and size 3 needs 7.

## `arcade`

```json
{ "type": "dungeons2:arcade", "config": {
    "block": "$inlay", "stair_block": "$stair", "impost_block": "$inlay_alt",
    "width": 5, "height": 5, "spacing": 2 } }
```

```
 .  C  C  C  .     crown
 S  .  .  .  S     shoulders: upside-down stairs
 I  .  .  .  I     imposts
 L  .  .  .  L     legs
 L  .  .  .  L
```

`width` (3–32) and `height` (3–8) are the arch's full size, and `spacing` is the plain wall between arches (0 pairs the legs into a pier). Leave out `stair_block` for a squared arch. The inside isn't cut: it's a *blind* arcade, so what's behind it shows through. The default needs a room 7 high.

## `door_jambs`

```json
{ "type": "dungeons2:door_jambs", "config": {
    "block": "$base", "base_block": "$inlay", "cap_block": "$inlay", "lintel_block": "$ornament" } }
```

A jamb each side of every doorway the room actually got, with an optional lintel over it. A two-wide door is framed as one opening. It's flush on purpose, so nothing sticks out where you walk. **A secret room's doorway is never framed.** Worth putting on a plain scheme: it shows the way out from across a dark room.

## Order

Fills first (`gradient`, then `panels`), then everything that marks a few cells (`diamond`, `arcade`, `pilasters`). Put `courses` before the arcade if a string course should run across the arches, and after it if the arches should interrupt it.

## Trim that renders inside out

DungeonBlocks cornices, mouldings and sills face the opposite way to vanilla stairs: use `toward_room` for them and `toward_wall` for vanilla stairs and slabs. A sill also needs `projection: 1`. See [Errors and Validation](Errors-and-Validation#trim-that-renders-inside-out).
