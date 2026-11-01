# Prefab Rooms and Templates

Hand-built pieces are ordinary structure templates (`.nbt`), built in game with Structure Blocks and placed by vanilla's jigsaw system through **template pools**. A pool is per theme, so a new theme gets its own pieces.

## The four kinds of piece

| Kind | Pool | Notes |
|---|---|---|
| **Rooms** | `rooms/<motif>/normal`, or `rooms/<motif>/<band>/normal` for one [stratum](Themes-(Motifs)#strata-changing-with-depth) | Single pieces, mixed in among generated rooms |
| **Boss rooms** | `end_rooms/<motif>/<small\|medium\|large>/normal` | The bottom floor's last room, one pool per dungeon size |
| **Transitions** | `transitions/<motif>/shaft_bottom`, plus a chain's own `<chain>/segment` and `<chain>/top` | Stairs, ladders and shafts between floors |
| **Entrance** | `entrance/<motif>/surface_entrance` → `descent_ladder` → `descent` | The surface building, the way down, and the first room |

A missing pool falls back to the classic one silently, and if that's missing too, the slot is generated. The `name` field inside a pool JSON is ignored: **a pool's id is its file path**.

## A pool element

```json
{
  "element": {
    "element_type": "dungeons2:dry_single_pool_element",
    "location": "dungeons2:rooms/classic/5x5_junction_1",
    "processors": "dungeons2:classic_weathering",
    "projection": "rigid"
  },
  "weight": 1
}
```

- **`element_type`**: use `dungeons2:dry_single_pool_element`, as every shipped pool does. It takes the same fields as vanilla's `minecraft:single_pool_element`, but ignores water already in the ground. With the vanilla element, stairs, slabs and walls placed where a cave or aquifer had water come out waterlogged. Water you authored is still placed.
- **`processors`** names the weathering list the piece ages with. See [Weathering](Weathering-and-Processors). The boss room pools use it to carry the dungeon's size (`classic_boss_weathering_large`), so the same boss room template can serve all three sizes.
- **`projection` must be `rigid`** for rooms, boss rooms and transitions. A `terrain_matching` piece won't fit the slot the planner measured for it, and is silently never placed.

## Building a template

- **Face north**, and keep the footprint **odd** in X and Z. The game rotates pieces itself.
- **Local Y 0 is the walking surface.** The floor you stand on is the template's bottom row of air; what's below is the slab.
- **Height:** a room can be up to the floor's headroom (15 blocks with the shipped [generation config](Generation-Config)).
- **Pits** need room below the walking surface; see [Generation Config](Generation-Config#pits-and-headroom).
- **Don't use Data structure blocks.** Jigsaw placement strips structure blocks out, and the cell is left as whatever rock the dungeon was dug from. Use the marker blocks below.
- **Don't fill empty space with bedrock** or other placeholder blocks. Use `structure_void` where the template shouldn't write anything.

## Doorways: jigsaw markers

Corridors attach to a template through `minecraft:jigsaw` blocks, told apart by their **name**.

**`dungeons2:door`**, a door candidate. Place one in **every wall cell where a corridor may attach**, at Y 0, at least 2 cells from any corner, with its front facing **out** of the room. Build the wall solid around it: the game cuts the doorway only where it actually connects a corridor, and an unused candidate becomes plain wall.

| Field | Value |
|---|---|
| Name | `dungeons2:door` |
| Target Name | `minecraft:empty` |
| Target Pool | `minecraft:empty` |
| Turns into | `minecraft:air` |

Mark generously: more candidates give better routes. A boss room keeps one entrance by design.

**`dungeons2:connector`**, a doorway you've already built. Same fields with the name `dungeons2:connector`, but build the real door or arch around it. The game connects to it without adding its own door, and leaves it as built either way, so put connectors only where an unused open doorway is acceptable.

**Assembly joints** join the pieces of a transition or entrance chain. They're ordinary vanilla jigsaw joints: the outgoing side names the next `pool` and the `target` jigsaw's name, and the receiving side just has its `name`. Only `pool` is theme-specific; `name` and `target` are labels and can be shared between themes.

## Transitions span exactly one pitch

A transition goes from one floor's walking surface up to the next one's, which is the [floor pitch](Generation-Config#the-floor-pitch-change-it-only-on-purpose): 22 blocks, shipped. Put `dungeons2:door` candidates on the bottom piece at its Y 0 and on the top piece at the upper floor's level. **A chain with no door markers at all is discarded.** A segmented chain must reach the pitch exactly in every combination it can assemble, and the log reports a mismatch as `[D2-SPAN]`.

## Markers for contents

These are ordinary blocks with items (`/give @s dungeons2:<marker>`), visible while you build. The weathering list turns them into the real thing when the room generates. **Their NBT keys are camelCase.**

| Marker | Becomes | Key NBT |
|---|---|---|
| `dungeons2:spawner_marker` | A spawner | `mobSetName`, `proximity`, `boss`, `escort`, `ranged_escort`. See [Mob Sets and Spawners](Mob-Sets-and-Spawners) |
| `dungeons2:chest_marker` | A chest (faces where you look) | `lootTable`, `treasure`, `boss`. See [Loot Tables](Loot-Tables) |
| `dungeons2:pot_marker` | One or more pot entities | `lootTable` (**required**), `minCount`, `maxCount`, `variants`, `effects` |
| `dungeons2:sarcophagus_marker` | A sealed two-block tomb | `lootTable`, `guardian`, `lootWeight`, `guardianWeight`, `emptyWeight` |

Place the **sarcophagus marker** where the tomb's foot goes, facing its head, and leave the head's cell **air**. Otherwise the marker is left standing and the log warns with `[D2-TOMB]`.

Every list a piece can use must include the processor for each marker type it contains, or the marker stays a marker.

## Limiting a template

A theme's `template_limits` caps how often an authored room appears. It is keyed by the template's id, the same string as the pool's `location`:

```json
"template_limits": {
  "dungeons2:rooms/classic/15x21_hall_1": { "max_per_dungeon": 1 },
  "dungeons2:rooms/classic/mud/7x11_store_room_1": { "max_per_floor": 1 }
}
```

`max_per_dungeon: 0` switches a room off without editing its pool. An id that matches no pool caps nothing, silently. To change how many hand-built rooms there are overall, use [`floor_cells_per_room_template`](Generation-Config#hand-built-room-frequency); pool weights only change which ones.

## Structure Block gotchas

- **Saving in game overwrites outside edits.** Save writes what's in the world, so a jigsaw field you patched in the `.nbt` by script is reverted the next time you press Save there. Edit in game, or load the corrected file before saving.
- `/place template dungeons2:<path>` places a template from the jar on its own, which is the quickest way to check its markers survived saving.
