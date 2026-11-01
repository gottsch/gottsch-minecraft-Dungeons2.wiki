# Hangings Slot

What hangs from the ceiling on a chain: a chandelier, meat hooks, a censer, manacles, a gibbet. There's always a player's height of air left underneath.

```json
"hangings": {
  "placement": "centre",
  "min_count": 1,
  "max_count": 1,
  "max_drop": 2,
  "variants": [ { "block": "dungeonblocks:chandelier" } ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `variants` | **required** | Weighted `{ "block": … }` fixtures |
| `min_count` / `max_count` | `1` / `2` | Rolled per room |
| `placement` | `free` | `centre`, `free` or `against_wall` |
| `min_drop` / `max_drop` | `0` / `1` | Chain links between the ceiling and the fixture |
| `chain` | `minecraft:chain` | What the links are made of. Takes a `$role` |

## Placement

- **`centre`**: the middle cell, for the one chandelier over a hall.
- **`free`**: anywhere inside the walls.
- **`against_wall`**: along the walls, away from doorways. A projecting cornice usually rules these cells out, since a fixture can't hang from a stair's underside.

No two hangings touch.

## It hangs from what's really there

Each hanging is placed after the rest of the room is built, so it hangs from a vault, a coffer rib or a beam if one is overhead, skips a cell with a column in it, and measures headroom from a dais or barrel beneath. **Headroom beats `drop`**: the chain is shortened until two rows of air are left, and only a cell that can't manage even that is skipped.

## Fixtures

| Block | Height | Notes |
|---|---|---|
| `dungeonblocks:chandelier` | 1 | Generates unlit |
| `dungeonblocks:censer` | 1 | Generates unlit; smokes once lit |
| `dungeonblocks:meat_hook`, `dungeonblocks:manacles` | 1 | |
| `dungeonblocks:gibbet` | 3 | Needs five rows of air: usually `min_height: 7` |
| `minecraft:lantern`, `minecraft:soul_lantern` | 1 | Placed hanging |

## Weathering

Chains age like everything else, and a broken link takes everything below it down too, so no fixture is left floating. **A fixture not in the table above must be added to the `dungeons2:hanging_sweep` list** in your weathering lists, or a broken chain will leave it in mid-air. See [Weathering](Weathering-and-Processors#the-sweeps).

Hangings take no floor space: a pot or barrel can stand underneath.
