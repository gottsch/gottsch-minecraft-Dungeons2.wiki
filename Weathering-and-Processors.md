# Weathering and Processors

Every piece of a dungeon, generated or hand-built, passes through a **processor list** as it's placed. That's where stone cracks and grows moss, timber rots, cobwebs gather and lichen spreads. It's also where marker blocks in hand-built rooms become pots, chests, tombs and spawners.

Processor lists are vanilla's own format, `worldgen/processor_list/*.json`, so the [Minecraft wiki's processor list page](https://minecraft.wiki/w/Processor_list) applies, and vanilla's `minecraft:rule` works alongside Dungeons2's processors.

## Which list a piece uses

| List | Used for |
|---|---|
| `classic_weathering` | Every classic piece by default: rooms, corridors, hand-built rooms, transitions |
| `classic_<band>_weathering` | Floors in a named [stratum](Themes-(Motifs)#strata-changing-with-depth): `classic_mud_weathering` for floor 0 and `classic_deepslate_weathering` for the deepest floor |
| `classic_entrance_weathering` | The surface entrance, much more severe |
| `classic_boss_weathering_small` / `_medium` / `_large` | The boss rooms, by dungeon size. These also carry the boss's mob set and loot table |

A generated piece looks for `<motif>_<band>_weathering`, then `<motif>_weathering`. A hand-built piece uses whichever list its template pool names in its `processors` field.

**A band's list replaces the motif's; it doesn't extend it.** So every list must include the non-weathering entries too: pot, chest, sarcophagus, spawner, the sweeps. Leave the spawner entry out of a band's list, and that band's spawner markers stay as marker blocks.

## The processors

| `processor_type` | What it does |
|---|---|
| `minecraft:rule` | Vanilla's block swap. **Drops block properties**, so never use it on stairs, slabs or walls |
| `dungeons2:aging` | Multi-stage decay chains that **keep** the block's properties (facing, half, shape, waterlogged). The workhorse |
| `dungeons2:surface_aging` | The same, with each rule limited to a `surface` and an `elevation` (below) |
| `dungeons2:rubble_scatter` | Lays rubble on the floor at the foot of a wall that aging broke |
| `dungeons2:decoration` | Neighbour-aware decoration: cobwebs, corner cobwebs, wall growth, floor and hanging growth, seagrass, and removing trim with nothing behind it |
| `dungeons2:pot` | Turns `pot_marker` blocks into pot entities |
| `dungeons2:chest` | Turns `chest_marker` blocks into chests |
| `dungeons2:sarcophagus` | Turns `sarcophagus_marker` blocks into sealed tombs |
| `dungeons2:spawner` | Turns `spawner_marker` blocks into mob-set spawners |
| `dungeons2:decoration_sweep` | Removes decoration that a later piece left with nothing to cling to |
| `dungeons2:hanging_sweep` | Removes the rest of a chain, lantern included, once aging broke a link |
| `dungeons2:support_sweep` | Removes anything left with no path to the ground |

## Aging

```json
{
  "processor_type": "dungeons2:aging",
  "agings": 3,
  "rules": [
    {
      "block": "minecraft:cobblestone",
      "output_blocks": [
        { "block": "minecraft:mossy_cobblestone", "probability": 0.30 },
        { "block": "dungeonblocks:rubble",        "probability": 0.25 },
        { "block": "minecraft:dirt",              "probability": 0.25 }
      ]
    }
  ]
}
```

### Probabilities are conditional

**Down a chain**, each stage rolls only if the one before it hit, and replaces it. The deepest stage reached is what you see:

| Result | Arithmetic | Rate |
|---|---|---|
| untouched | 1 − 0.30 | 70% |
| mossy cobblestone | 0.30 × (1 − 0.25) | 22.5% |
| rubble | 0.30 × 0.25 × (1 − 0.25) | 5.6% |
| dirt | 0.30 × 0.25 × 0.25 | 1.9% |

So raising a later stage *reduces* the one above it.

**Two rules for the same block** are tried in order, and the second only gets what the first declined. To give the k-th rule a share `s_k` of the block, author:

```
p_k = s_k / (1 − (s_1 + … + s_(k−1)))
```

| You want | Rule 1 | Rule 2 | Rule 3 |
|---|---|---|---|
| 30% / 30% | 0.30 | 0.43 | |
| 30% / 30% / 20% | 0.30 | 0.43 | 0.50 |
| 10% / 10% / 10% | 0.10 | 0.111 | 0.125 |

Some splits are impossible: if earlier rules already claim most of the block, the formula asks for more than 1.

**`agings`** caps how many stages of a chain apply. A cap lower than your longest chain silently cuts the end off it, so raise it whenever you add a stage.

**What chains and what doesn't.** Stages inside one rule chain. Rules inside one processor do **not**: a rule keyed on another rule's output never sees it. Separate processor entries **do** chain, because each entry sees the previous entry's output. To build a multi-step chain from vanilla `minecraft:rule`, give each step its own entry, and remember that each step then catches every block of its input type, not only the ones the step above produced.

### Surfaces and elevation

`dungeons2:surface_aging` adds two optional gates to each rule, and both must match:

- **`surface`**: `any`, `floor` (the piece's bottom row), `above_floor`, `wall`, `ceiling` or `joist` (something hung under a ceiling, like a beam).
- **`elevation`**: `any`, `base`, `middle` or `crown`, which are thirds of the piece's height.

```json
{ "surface": "wall", "elevation": "crown", "block": "minecraft:stone_bricks",
  "output_blocks": [ { "block": "minecraft:air", "probability": 0.6 } ] }
```

The classic entrance uses elevation to collapse from the top down, so it looks ruined rather than evenly riddled with holes.

Two rules, both enforced by the mod's tests on shipped lists and easy to break in your own:

- **Don't mix gated and ungated aging in one list.** An ungated `dungeons2:aging` beside a `surface_aging` ages the same cells twice.
- **A `wall`, `ceiling`, `joist` or `elevation` rule runs later than everything else**, because it needs the whole piece to answer. A `minecraft:rule` entry can never see its output, and it must be keyed on the already-decayed block ids, since the rule processors have run by then.

## Decoration

`dungeons2:decoration` probabilities are **absolute**: one roll per eligible cell.

| Field | What grows, and where |
|---|---|
| `cobwebs` | A cobweb in air beside a wall |
| `corner_cobwebs` | An angled web gathered into a wall-floor or wall-ceiling corner. It orients itself |
| `wall_growth` | Lichen, mold and the like on a wall face, spreading in patches: `bonus` per neighbouring growth, capped at `max` |
| `dirt` | What counts as dirt for the next two (blocks or tags) |
| `floor_growth` | On top of dirt: mushrooms, moss, grass |
| `hanging_growth` | Under dirt: hanging roots |
| `underwater_growth` / `floating_growth` | On the piece's own water: seagrass, lily pads |
| `unsupported` | Blocks (by tag) that delete themselves when the wall behind them is gone: corbels, ledges |

Palettes are weighted, and an entry can be a bare id (weight 1), a weighted block, or **a mob**:

```json
"floor_growth": {
  "probability": 0.35,
  "blocks": [
    { "block": "minecraft:brown_mushroom", "weight": 10 },
    { "entity": "dungeons2:shrieker", "weight": 1 }
  ]
}
```

That's how the Shrieker and Violet Fungus grow out of rotted floors. Only `floor_growth`, `hanging_growth` and `floating_growth` can place a mob.

## The sweeps

- **`decoration_sweep`** must name the same blocks as the `decoration` entry, field by field. It removes growth and webs whose support a later piece took away.
- **`hanging_sweep`** lists every block in a hanging run, links and fixture: `"hanging": { "blocks": [ "minecraft:chain", "dungeonblocks:dungeon_lantern", … ] }`. A lantern left off the list is left floating.
- **`support_sweep`** keeps anything connected to the ground in any of six directions, so lintels and corbels survive. Use `ignore` for a block whose support it can't see, and `nonstructural` for things like ladders and chains, which can be held up but don't hold anything else up.

## Order

Within a list, order matters:

1. aging (ungated first, if you have both)
2. `rubble_scatter`
3. `decoration`
4. `pot`, `chest`, `sarcophagus` (before the sweeps)
5. `decoration_sweep`
6. `hanging_sweep`
7. `support_sweep`, **last**

The `spawner` entry can go anywhere.

## Traps

- **A bad block id is a warning, not an error.** An unknown id becomes air: a typo in an **output** deletes blocks at that rate, and a typo in a **source** makes the rule do nothing. Read the log.
- **Rates are per block, and a room has few of any one block.** A 5% rule on a block a template holds a dozen of means about half of those rooms show nothing. Count the blocks before deciding a rule is broken.
- **Avoid falling blocks.** Sand and gravel in a ceiling rain down on players; `dungeonblocks:rubble` looks the same and stays put.
