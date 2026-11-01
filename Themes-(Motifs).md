# Themes (Motifs)

A **motif** is a dungeon's theme: what it's built from, how its corridors are shaped, how its rooms are dressed, and what lives in it at each depth. The shipped motif is **classic**.

> **Note:** a dungeon generated in the world currently always uses `classic`. You can rework `classic` freely, or build a new motif and see it with `/d2-generate <pos> <size> <floors> <motif>`, but a new motif won't yet appear in the world on its own.

## A motif is a folder

```
data/dungeons2/dungeons2/motif_config/classic/
  base.json      materials, palette, walls, ceiling, doors, corridors; loot, tombs and monsters by depth
  schemes.json   room schemes
  strata.json    what changes with depth
  echelon.json   monster scaling with depth
```

Every file in the folder is read and merged, in file-name order, so split it however you like. A single `motif_config/<motif>.json` also works, for a small motif. The files from other datapacks are merged in too, because matching is on the folder name, not the namespace.

| What | How it merges |
|---|---|
| A section (`wall`, `ceiling`, `door`, `corridor`, `floor`, `echelon`) | The last file that writes one **wins it whole**; nothing merges inside it |
| A depth table (`chest_loot_by_floor_index`, `tomb_contents_by_floor_index`, `mob_sets_by_floor_index`, `strata_by_floor_index`) | **Replaced whole** by the last file that writes one, because a progression spliced from two packs is a curve nobody authored |
| `palette`, `template_limits` | **Merged key by key**: a later file adds or retunes one entry and leaves the rest |
| `schemes` | **Appended**. A scheme that reuses an earlier scheme's `name` **replaces** it in place |

The rule of thumb: a coherent whole is replaced, and a set of independent entries is merged.

Within your own pack, two files using the same scheme name is a mistake: one of them silently disappears.

## Every block, required

Every section is optional, but a section you write must be complete. Leave out `door` and you get a default door. Write a `door` with no `lintel` and the pack **fails to load**. A half-filled section never quietly borrows a block you didn't choose.

## The palette and `$roles`

`palette` names the motif's materials once, as **roles**:

```json
"palette": {
  "base":   "minecraft:stone_bricks",
  "shaft":  "dungeonblocks:stone_bricks_pillar_block",
  "stair":  "minecraft:stone_brick_stairs",
  "accent": "minecraft:deepslate_bricks"
}
```

Anywhere a block id goes, write `$role` instead: `"wall": "$base"`, `"block": "$shaft"`. Roles are resolved when a room is built, against the palette **of that depth**, so one scheme repaints itself in whatever each floor is made of. That's what strata are for.

- Declare a role **without** the `$`. Refer to it **with** one.
- A palette value is always a real block id, never another role.
- Naming a role no palette declares is a load error that lists the roles that do exist.
- A literal block id is invisible to every palette. If a deeper floor would want a block in its own material, make it a role.

### Two roles worth knowing

- **`floor_accent`** is the flat stone a floor pattern sets into the paving: a border's corners, a cross, a checkerboard's second block. Keep it separate from `footing`, which is the base of a column.
- **`springing_inlay`** is the course a rising vault springs from: the ring at its lip and a double barrel's spine. Keep it separate from `inlay`, which every flush border and course trim also uses.

## The sections in `base.json`

| Section | What it sets |
|---|---|
| `wall`, `ceiling` | The block every room's walls and ceiling are built from, plus a wall `pattern` every room gets |
| `floor` | The room floor's `base` block, and an optional `pattern` under every room's scheme |
| `door` | `door`, `lintel` and sill `floor` blocks, and `probability`: the chance (0–1) a doorway gets a door at all |
| `corridor` | Corridor floor and ceiling, height, profile, styles, trim, descents and traps (below) |
| `chest_loot_by_floor_index` | Which loot tables chests use, by depth. See [Loot Tables](Loot-Tables) |
| `tomb_contents_by_floor_index` | What sealed tombs hold, by depth. See the [Tombs Slot](Tombs-Slot) |
| `mob_sets_by_floor_index` | Which monsters spawners draw from, and their difficulty, by depth. See [Mob Sets and Spawners](Mob-Sets-and-Spawners) |

## Corridors

```json
"corridor": {
  "floor": "minecraft:cobblestone", "alternate_floor": "$base", "ceiling": "$base",
  "height": 7, "narrow_height": 6,
  "profile": "arched", "arch_block": "minecraft:stone_brick_stairs",
  "traps": { "chance": 0.25, "options": [ ... ] },
  "styles": [ ... ]
}
```

- **`height`** (5–8) is the corridor's full height, floor to ceiling. **`profile`** is `flat` or `arched`: an arch turns the row under the ceiling into stair haunches. It needs an `arch_block` and a `height` of at least 6.
- **`narrow_height`** drops the ceiling where a corridor is a single cell wide. Leave it out for no drop.
- **`styles`** is a weighted list of named corridor geometries. Each floor rolls one, and every corridor on that floor matches. A style restates the shape fields above and can add:
  - **`courses`**: trim along the corridor walls, the same as room wall courses (see the [Wall Slot](Wall-Slot)).
  - **`descent`**: corridors that step down and back up with stairs. `chance` is per corridor; `min_depth`/`max_depth` bound the drop, and `run` and `landing` shape the stairs.
- **`traps`**: the chance a corridor gets one trench trap across a straight run, and the weighted trap kinds. See the [Pit Slot](Pit-Slot).

## Mood biomes

A motif can paint its pieces with a biome. It sets the fog, particles and ambient sound, and never the monsters: `spawn_overrides` on the structure own those.

```json
"biome": "dungeons2:stone_halls",
"template_biomes": {
  "dungeons2:rooms/classic/11x11_sewer_1": "dungeons2:flooded_cistern"
}
```

- **`biome`** at the top of the motif covers every floor's pieces.
- **A band's `biome`** in `strata_by_floor_index` overrides it for that band's floors. A band with no `biome` uses the motif's, not the band above's.
- **`template_biomes`** gives one hand-built template its own biome, painted last over its own box. Files merge it key by key.
- A biome that isn't registered is reported once in the log, and those pieces keep the biome of the ground around them.

**Fog depth comes from biome tags.** Add your biome to one of `#dungeons2:dark_fog/shallow`, `middle`, `deep` or `haze`. The first three pull the fog in further at each step. `haze` is a thick fog in the biome's own full colour, as `molten_halls` uses. The fog's colour is the biome's `fog_color`, so it stays the same day and night.

Biomes are painted only when a dungeon generates, so a change here affects new dungeons only.

## Strata: changing with depth

`strata_by_floor_index` lists **bands**. Each floor uses the band with the highest `min_floor_index` at or above it, and that band is laid over `base.json`:

```json
"strata_by_floor_index": [
  { "min_floor_index": 0, "name": "mud", "palette": { ... }, "wall": { ... }, "corridor": { ... }, "schemes": [ ... ] },
  { "min_floor_index": 1 },
  { "min_floor_index": 2, "floor": { ... } },
  { "min_floor_index": 4, "name": "deepslate", "palette": { ... }, "floor": { ... } }
]
```

- A band's **palette overlays** the base palette: it restates only the roles it changes.
- A band's **sections replace** the base's whole, like a later file does.
- A band's **schemes merge by name**: the band can add schemes, or replace a base scheme, for its floors only.
- **An empty band** (`{ "min_floor_index": 1 }`) means "plain `base.json` from here down". It is how classic stops being mud below the first floor.
- **`name`** switches on that band's own files: hand-built rooms from `rooms/<motif>/<name>/normal` and weathering from `<motif>_<name>_weathering`. An unnamed band uses the motif's.
- Floor index 0 must be covered, and **the deepest floor any dungeon reaches is index 4** (a large dungeon's fifth floor). A band starting at 5 is never used, and nothing warns you.

Classic uses this for a mud-and-timber first floor, stone below it, an andesite checkerboard floor from the third floor down, and deepslate on a large dungeon's fifth floor.

## Monster scaling: `echelon.json`

Used only when **Enemy Echelons API** is installed. These are the factors per step of difficulty, and each depth band's `difficulty` in `mob_sets_by_floor_index` says how many steps:

```json
{ "echelon": { "hp_factor": 0.2, "damage_factor": 0.15, "armor_factor": 0.1,
               "knockback_resist_increment": 0.05, "speed_factor": 0.03, "xp_factor": 0.25 } }
```

Bosses are never scaled.
