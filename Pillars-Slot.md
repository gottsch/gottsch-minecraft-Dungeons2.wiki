# Pillars Slot

Free-standing columns **in the room**, not against a wall. For columns set into the wall, use `pilasters` in the [Wall Slot](Wall-Slot).

```json
"pillars": {
  "patterns": [
    {
      "type": "dungeons2:grid",
      "block": "$shaft",
      "base_block": "$footing",
      "cap_block": "$footing",
      "base_properties": { "base": "up" },
      "cap_properties": { "base": "down" },
      "config": { "spacing": 4, "inset": 2 }
    }
  ]
}
```

Note that the blocks sit **outside** `config`, beside `type`; only the layout's `spacing` and `inset` go inside. `patterns` is required.

## Layouts

| `type` | Draws | `config` |
|---|---|---|
| `dungeons2:grid` | An even lattice across the room: a hypostyle hall, a crypt | `spacing` (4), `inset` (2) |
| `dungeons2:colonnade` | Two rows along the room's **longer** side, with an aisle between | `spacing`, `inset` |
| `dungeons2:quartet` | Four columns marking a square at the centre | `spacing`, `inset` |
| `dungeons2:centre` | **Exactly one** column at the centre | `inset` only |

## The column

| Field | Default | Meaning |
|---|---|---|
| `block` | **required** | The shaft |
| `base_block` / `cap_block` | `block` | The bottom and top rows |
| `properties` | `{}` | Shaft properties |
| `base_properties` / `cap_properties` | `properties` | Properties for the base and cap rows |
| `thickness` | `1` | Columns `thickness` × `thickness` across: 2 is a 2×2 pier |

**DungeonBlocks pillar bases read backwards:** `base: up` on the floor and `base: down` for the capital.

A column fills every row from floor to ceiling. In a low room it's all base and capital, so add a `min_height` if you want the shaft to show.

## How each layout behaves

- **`grid`** tiles the room, so bigger rooms get more columns. At `spacing: 4, inset: 2`, a 9-wide room gets one centred column, 11–13 wide a 2×2, and 15 wide a 3×3. Below 9, nothing.
- **`colonnade`** only draws in a room that's longer than it is wide by at least one `spacing`. In a square room it draws **nothing**. Listing a `grid` beside it isn't a fallback: in a room where both fit, both draw. Give a colonnade scheme a wall or ceiling treatment too, so rooms it declines still get dressed.
- **`quartet`** is always four columns, and its square doesn't grow with the room. It shrinks to fit a small room. A 7-wide room's interior is only 5 across, so it needs `inset: 1`. Give it a wider `spacing` than your `grid`, or the two land on the same columns.
- **`centre`** is always one column. `inset` here is only a veto: a room too small to keep that clearance gets no column, and the column never moves off-centre. `spacing` is a load error. Pair it with a `cross` or `spokes` floor, which are centred on the same cell.

## Rules the game keeps for you

- **A column in a doorway's way is dropped whole**, never cut off above the door. A thick column is placed whole or not at all.
- **Pots move aside** for columns, and so do platforms. A dais that would overlap a column isn't built.
- An even `thickness` can't be centred in an odd room. Use odd thicknesses with centred floor patterns.

## Size bands

Each layout suits different rooms. Classic gates them like this:

| Scheme | Layout | Gate |
|---|---|---|
| `quartet_hall` | `quartet` | `min_size: 7`, `max_size: 7`, `min_height: 6` |
| `hypostyle_hall` | `grid` | `min_size: 9`, `min_height: 7` |
| `colonnaded_hall` | `colonnade` | `min_size: 9`, `min_height: 7` |

**Two schemes in the same size band split it; two in different bands don't.** Adding a pillar scheme at `min_size: 9` takes rooms from every other scheme there. Capping one at `max_size: 7`, where few schemes compete, adds columns without taking anything from the rest. Before adding a scheme, check which band it lands in.
