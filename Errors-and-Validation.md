# Errors and Validation

Dungeons2 checks its datapack files strictly. The rule is simple: **leaving a field out gives you its default, but writing something wrong is an error.** Nothing wrong is silently ignored, because a setting that quietly does nothing is far harder to find than one that fails.

Keep the game log open while you author. Errors appear when the pack loads, at startup or on `/reload`.

## What fails the load

These stop the pack loading, with a message naming the file, the field and the problem.

**A misspelled field name** inside a room scheme, at any depth:

```
unknown field 'widht' -- did you mean 'width'? (known fields: type, courses, block, ...)
```

That also means you can't keep your own notes or metadata fields inside a scheme. Nothing can tell a deliberate spare field from a typo. Put notes in `//` comments instead.

**A bad value.** `"weight": "eight"`, a `probability` of `1.5`, a `corridor_width` of `5`, a negative `thickness`. A value out of range is never clamped to something that fits.

**`"weight": 0`.** It looks like "off", but the minimum weight is 1. To disable a scheme, delete it, or override it with gates no room meets.

**An unknown pattern `type`:**

```
unknown floor pattern type 'dungeons2:mosiac'. Registered: dungeons2:border, dungeons2:checkerboard, ...
```

Three things cause it: a typo, a mod you've named that isn't installed, or a bare id like `"speckle"` (which reads as `minecraft:speckle`). Qualify every type with its namespace.

**A field on the wrong side of `config`.** `config` holds the fields the *type* reads; the gates and the entry's own fields sit outside it. Either mistake is an error naming the key.

**An unquoted property value.** `properties` values are strings: write `{ "half": "top", "waterlogged": "false" }`, not `"waterlogged": false`.

**An incomplete section.** A `door` with no `lintel`, or an `arched` corridor with no `arch_block`. Every block in a section you write is required.

**Impossible gates.** A `max_height` below its own `min_height` fits no room, so it's an error, on a scheme, a slot or a single course.

**An undeclared role.** `$shaft` used where no palette in scope declares `shaft`. The message lists the roles that are declared.

## What logs a warning but still loads

**An unknown block id.** Minecraft turns a block id it doesn't know into air, so a misspelled block or a block from a missing mod would simply never appear. Dungeons2 logs a warning naming it. In room schemes the affected entry is skipped: a bad block in a `floor` entry leaves a plain floor, in a `wall` courses entry a plain wall, and in a `ceiling` just that one pattern.

**A missing `extends` parent.** The child scheme is dropped from the roll, and the log gets one line starting `motif '<name>':`. Check for these after renaming anything.

## What's silent: check these yourself

- **A misspelled top-level key.** The top level of a motif file isn't closed: `"scheems"` loads and does nothing. If a whole file seems to have no effect, check its top-level keys first.
- **A missing template pool.** If a pool your motif or stratum would use doesn't exist, Dungeons2 falls back to the classic pool without complaint.
- **A gap in your gates.** A room that matches no scheme generates bare.
- **Dead content.** A slot gated outside its own scheme's range never draws.
- **A depth band that's never reached.** The deepest floor any dungeon has is index 4, so a band starting at 5 never applies.
- **A block's default state.** Every property you don't write takes the block's default, and the default may not be what you mean: a lantern placed without `"lit": "true"` is dark. Write every property that matters.

## "My scheme never appears"

1. Check the log. A misspelled field fails the load and names itself.
2. Are its gates excluding it? `min_height: 7` alone rules out a large part of the dungeon, and an upper bound can rule it out too.
3. Is its weight tiny next to the schemes it competes with?
4. Is another file overriding it with the same `name`?
5. Is it there but invisible: the same block as the wall, or weathered away?
6. If only part of it is missing, check that slot's own gates.

## Trim that renders inside out

`dungeonblocks` cornices, mouldings and sills face the opposite way to vanilla stairs:

| Block family | A cornice wants |
|---|---|
| `minecraft:` stairs and slabs | `"orient": "toward_wall"` |
| `dungeonblocks:` moulding, cornice, sill | `"orient": "toward_room"` |

And any sill block needs `"projection": 1`. Set flush in the wall, it reads as a recess.
