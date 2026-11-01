# Secret Slot

Makes a room a **secret room**: a dead end whose only doorway is shut with a hidden door in the wall's own stone. From the corridor it looks like more wall. Two torch sconces hang beside it; one of them is a lever, and pulling it opens the door. Inside, a pedestal in the middle shows one prize.

```json
{
  "name": "secret_vault",
  "weight": 4,
  "max_size": 9,
  "secret": {
    "pedestal_loot_tables": [ { "loot_table": "dungeons2:pedestals/secret" } ]
  },
  "chests": {
    "min_count": 1, "max_count": 1, "mimic_chance": 0.0,
    "variants": [ { "block": "minecraft:chest" } ],
    "loot_tables": [ { "loot_table": "dungeons2:chests/secret" } ]
  }
}
```

| Field | Default | Meaning |
|---|---|---|
| `pedestal_loot_tables` | none | Weighted loot tables, one drawn per room. Leave it out for no pedestal |

`"secret": {}` on its own is a complete secret room: the door and the lever. Everything inside comes from the scheme's other slots.

## Which rooms can be secret

The game decides; you don't. A secret scheme only rolls in a room that:

- is generated (not hand-built, and not the boss room);
- has exactly **one** doorway, **one** block wide;
- opens onto a **corridor**, not straight into another room;
- has corridor in front of the wall beside the door, for the lever;
- has a wall stone with a hidden door: stone bricks (plain, mossy or cracked), bricks, deepslate bricks or mud bricks.

Everywhere else, secret schemes are filtered out before weights are added up. So **a secret scheme's weight is how common secret rooms are**, competing only with the other schemes that fit a small dead end.

## What the game builds for you

- The hidden door, always hung, with the wall block as its lintel.
- The lever on one side, picked at random, and a plain torch sconce on the other as a decoy.
- Weathering leaves the door, its lintel and the sconce walls alone, so nothing gives it away.
- `door_jambs` don't frame it.

## Authoring a good one

- **Keep the `wall` slot off the doorway's rows.** A flush course across rows 0–2 stops at the hidden door and gives it away from the corridor.
- **Cap the size.** `max_size: 9` makes it a vault, not a hall.
- **The pedestal takes the middle** once the pit, partition, columns and daises have taken their cells.
- **A pedestal shows one stack**, so make its table roll one item.
- **Make the chest certain**: `mimic_chance: 0.0` and a count of exactly 1. Finding the lever was the test.
- **Arm the pedestal**, if you like, with a `dungeons2:hidden_moat` pit. See the [Pit Slot](Pit-Slot#traps).

## Counter-items

If the dungeon's boss has a counter-item (the Mirror Shield or the Boots of Shock Absorption), a room that can be secret is **forced** to roll a secret scheme, and the item goes on its pedestal instead of the pedestal table's prize. With no such room, the item goes in an ordinary chest. **So every theme should keep at least one secret scheme that fits small rooms.**
