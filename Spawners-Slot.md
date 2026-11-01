# Spawners Slot

Monsters, drawn from a [mob set](Mob-Sets-and-Spawners). Two kinds:

- **`proximity`** (the default): an invisible block that releases its mobs all at once, the first time a player comes within range, and then disappears. An ambush.
- **`vanilla`**: Minecraft's own spawner cage, which keeps producing until it's broken or lit up (unless it has `ignore_light`).

```json
"spawners": {
  "min_count": 0,
  "max_count": 1,
  "proximity": 12
}
```

## Fields

| Field | Default | Meaning |
|---|---|---|
| `min_count` | `1` | Fewest spawners in the room. `0` is how you say "sometimes" |
| `max_count` | `1` | Most spawners |
| `type` | `proximity` | `proximity` or `vanilla` |
| `proximity` | **required** for `proximity` | Trigger distance in blocks, 1–64. **Not allowed** on a `vanilla` spawner |
| `mob_sets` | the theme's depth table | Weighted `{ "mob_set": "<id>", "weight": n }`. Leave it out to use the floor's sets |
| `min_mobs` / `max_mobs` | the set's `count` | An exact override of how many mobs one trigger releases |
| `ignore_light` | `false` | A `vanilla` cage that spawns at any light level. **Not allowed** on a `proximity` spawner, which already ignores light |

## Which monsters: leave it to the floor

**Leave `mob_sets` out**, and the room draws from the theme's `mob_sets_by_floor_index` for the floor it's on. One hall scheme then gets nastier the deeper it rolls, without a copy per depth. Classic's halls all do this.

Name `mob_sets` only for a themed room that should always hold the same thing. An **empty** list is a load error: leaving the key out and writing `[]` are different things.

## How many

- **Mobs per trigger** come from the mob set's `count`, plus the floor band's `bonus_mobs`. `min_mobs`/`max_mobs` on the slot replace both.
- **Spawners per room:** the count is rolled between `min_count` and `max_count`, so `0`–`1` puts a spawner in about half the rooms the scheme dresses. There's no probability field; this is the knob.
- **Spawners per dungeon** follow which schemes carry the slot. Classic gives it to the halls and not to `plain`, so small rooms stay quiet. Raising `min_count` only crowds the halls further.
- **A slot gate is the gentlest knob.** `min_size: 9` on the slot keeps the scheme's small rooms quiet without changing any scheme's odds.

## Placement

- Anywhere in the interior, but never just inside a doorway, so the mobs appear in the room and not in the corridor behind you.
- Not on columns, daises or the cells pots take. Two spawners never share a cell.
- The mob set is drawn when the dungeon generates. A proximity spawner picks its mobs when it fires, so editing a mob set changes existing worlds' proximity spawners; a vanilla cage has its mobs written in at generation, so it doesn't change.

## Vanilla cages

A cage gets the whole mob set, so it keeps varying what it spawns. Its spinning display mob is a separate draw and may be the rare one. A set with no usable mobs places no cage at all, rather than an empty one spinning a pig. Most of classic's schemes offer a cage as one of their spawner options, beside the hidden ambush and no spawner at all.

### Cages in lit rooms: `ignore_light`

A cage only spawns where it's dark, so a cage next to braziers or lanterns does nothing. Set `"ignore_light": true` and it spawns in any light.

- **The player loses a counter.** Lighting a cage up no longer stops it; only breaking it does. Use it where the light is part of the room's look, not as a way to make rooms harder.
- **It skips the mob's own spawn rules too**, not just the darkness check. Mobs still won't spawn inside walls.
- Classic turns it on for `hall`'s cages, because a hall can be dressed with braziers.

## Difficulty

With **Enemy Echelons API** installed, spawned mobs are scaled by their floor band's `difficulty`. See [Mob Sets and Spawners](Mob-Sets-and-Spawners#monsters-by-depth). This applies to both kinds of spawner. It's read when the mob spawns, so a datapack change affects existing spawners.

## Silent failure

A spawner is invisible. One that drew a set that doesn't exist, or never fires, looks exactly like a room with no spawner. Check set ids carefully.

For hand-built rooms, use the spawner marker instead. See [Mob Sets and Spawners](Mob-Sets-and-Spawners#spawners-in-hand-built-rooms-the-marker).
