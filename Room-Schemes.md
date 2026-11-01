# Room Schemes

A generated room isn't decorated surface by surface. Each room makes **one choice for the whole room**, and that choice is a **scheme**: a named, weighted style that can say something about the floor, walls, ceiling, pillars, props, loot and monsters, or about none of them.

Schemes live in a motif's `schemes` list (classic keeps them in `motif_config/classic/schemes.json`), and a [stratum](Themes-(Motifs)#strata-changing-with-depth) can add its own for its floors.

## Why one roll

Rolling each surface separately would be easier, and it would look terrible: a formal checkerboard floor under rough bare walls, crown moulding above a ceiling that ignores it. One roll means every part of a room comes from a combination someone authored.

The cost: **if you want two things together, some scheme has to say both.** And because every room makes the one roll, making one scheme more common makes all the others rarer.

## Anatomy

```json
{
  "name": "joisted_hall_stone",
  "weight": 12,
  "min_size": 9,
  "min_height": 7,
  "wall":    { "patterns": [ ... ] },
  "ceiling": { "patterns": [ { "type": "dungeons2:joists", "config": { ... } } ] },
  "pots":    { "min_count": 1, "max_count": 2, ... }
}
```

| Field | Default | Meaning |
|---|---|---|
| `name` | **required** | Unique id. Used to override the scheme, and in error messages |
| `weight` | `1` | How likely, relative to the other schemes **this room is eligible for**. At least 1 |
| `min_size` / `max_size` | none | Eligible only if the room's **smaller** side, walls included, is within these |
| `min_height` / `max_height` | none | Eligible only if the room's full height is within these |
| `min_floor_index` / `max_floor_index` | none | Eligible only on these floors. 0 is the entrance floor |
| `min_doors` / `max_doors` | none | Eligible only for rooms with this many ways in. A dead end has 1 |
| `extends`, `abstract` | none | Share content between schemes (below) |
| the slots | none | What the scheme draws. Each has its own page: see [Room Scheme Slots](Room-Scheme-Slots) |

A scheme with no slots is a valid, undecorated room:

```json
{ "name": "plain", "weight": 12 }
```

## Every slot: `type` and `config`

A treatment names its **`type`**, a registry id, and puts its own fields in **`config`**:

```json
"ceiling": { "patterns": [ { "type": "dungeons2:coffers", "config": { "block": "$inlay", "spacing": 3 } } ] }
```

Only `type`, the gates and a few flagged fields sit outside `config`. A type nothing registered is a load error, never a silently plain surface. Because they're registries, other mods can add types.

## One slot, several options

A slot can hold a weighted **list of options** instead of one treatment, and one option is rolled per room:

```json
"wall": [
  { "weight": 3, "patterns": [ { "type": "dungeons2:pilasters", "config": { ... } } ] },
  { "weight": 3, "patterns": [ { "type": "dungeons2:diamond",   "config": { ... } } ] },
  { "weight": 4, "none": true }
]
```

This gives you combinations for free: a scheme with three wall options and three ceiling options is nine rooms.

- **Every list needs an explicit `"none": true` option** unless you mean every room to draw something. Three ceiling options and no `none` puts a ceiling in every room the scheme dresses.
- **Slots roll independently.** If two slots must agree, such as a grid of pillars lining up with ceiling beams, write them as one whole-room scheme instead.
- Options a room's size rules out are dropped before the weights are added up.

## How a scheme is picked

1. **Filter.** Drop every scheme whose gates this room fails: size, height, floor, doors.
2. **Roll.** Add up the weights of the survivors only, and pick one.

An excluded scheme's weight leaves the pool entirely, so the survivors keep their proportions. That means a scheme's "share" depends on the room:

| Scheme | weight | min_height |
|---|---|---|
| `plain` | 12 | |
| `checkerboard` | 4 | |
| `crown_moulding` | 8 | 7 |
| `grand_hall` | 6 | 7 |

In a room 7 or taller, all four compete: `checkerboard` wins 4 times in 30. In a 5-high room the two tall schemes are filtered out first, and `checkerboard` wins 4 times in 16.

**A scheme's weight is not how often you'll see it.** A heavy scheme with tight gates can be rare, because few rooms qualify. Look at the dungeon, not the arithmetic.

### Upper bounds keep big rooms grand

A `min_size` pushes a scheme up into larger rooms, but nothing stops a modest scheme competing in your biggest halls too, however heavy you make the grand ones. Weight decides who wins; only a gate removes a competitor:

```json
{ "name": "cosy_alcove", "weight": 6, "max_size": 7 }
```

### Don't leave a hole

With upper bounds and floor gates, it's possible for some rooms to match no scheme at all, and they generate bare with no error. **Keep at least one scheme with no gates at all.**

## Gating one slot

The same gates can go on a single slot, or on a single entry inside a slot (one wall course, one ceiling pattern). Then only that piece is skipped, and the rest of the scheme still draws:

```json
{
  "name": "plain",
  "weight": 12,
  "wall": { "patterns": [ { "type": "dungeons2:courses", "config": { "courses": [
    { "block": "$plinth_left", "alternate_block": "$plinth_right", "alternate": "strict" },
    { "block": "$stair", "anchor": "top", "projection": 1, "orient": "toward_wall",
      "properties": { "half": "top" }, "min_height": 6 }
  ] } } ] }
}
```

Every room gets the plinth; rooms 6 or taller also get the cornice. That's one scheme where it used to take two.

| A gate on… | Decides | Changes other schemes' odds? |
|---|---|---|
| the scheme | whether the scheme is in the running at all | **Yes** |
| a slot or entry | whether that part draws, once the scheme has won | No |

Watch for **dead content**: a slot gated outside its own scheme's range (a wall needing height 9 in a scheme capped at 7) loads fine and never draws.

## Sharing content: `extends`

For variants that differ in **content**, not size: write the shared part once, as an abstract parent.

```json
{ "name": "grand_hall", "abstract": true,
  "wall": { ... },
  "pots": { ... } },

{ "name": "joisted_hall_stone", "extends": "grand_hall",
  "weight": 12, "min_size": 9, "min_height": 7,
  "ceiling": { ... } }
```

- **`abstract: true`** keeps the parent out of the roll. (You can't silence a scheme with `weight: 0`; it's an error.)
- **A slot the child writes replaces the parent's whole.** Nothing merges inside a slot.
- **`weight` and every gate are never inherited.** Restate them. A child that inherits the parent's tall-room content but not its `min_height` will draw it in rooms too short for it.
- **The parent can be in another file**, even another datapack, so retuning one parent restyles every child.
- **One level only.** A parent can't itself extend.
- A child whose parent is missing is dropped from the roll, with one error in the log.

## Know your room

- **Sizes include the walls.** A 9×9 room is 7×7 inside, and a 7-high room has 5 open rows.
- **Generated rooms are always odd-sized**, from 7×7 up. Smaller rooms come only from hand-built templates.
- **Room height falls as rooms grow** (see [Generation Config](Generation-Config#room-heights-room_height_bands)), so the tallest rooms are small and the biggest halls are low. `min_height: 7` rules out a large share of the dungeon.
- **The bottom three rows of every wall are spoken for**: two for the doorway, one for its lintel. That's why a 5-high room has no space for trim.

```
       ┌──────────────┐  ← ceiling
row 4  │              │
row 3  │              │
row 2  │  ▓▓ lintel   │
row 1  │  ░░ door     │
row 0  │  ░░ door     │  ← pots stand here too
       └──────────────┘  ← floor
```

## See also

- [Room Scheme Slots](Room-Scheme-Slots): one page per slot.
- [Errors and Validation](Errors-and-Validation): what each scheme error means.
