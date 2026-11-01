# Loot Tables

Dungeons2's loot tables are ordinary vanilla loot tables under `data/dungeons2/loot_tables/`. Replace one in your datapack to change what it holds. To change **which** table is used where, see below.

## The shipped tables

| Table | Used for |
|---|---|
| `chests/classic_shallow` | Chests on the upper floors |
| `chests/classic_deep` | Chests on the lower floors |
| `chests/classic_hoard` | The richest ordinary chests, on the deepest floor |
| `chests/classic_boss_small` / `_medium` / `_large` | The boss chest, by dungeon size |
| `chests/classic_tomb_shallow` / `classic_tomb_deep` | Grave goods in sealed tombs |
| `chests/secret` | The chest in a secret room |
| `chests/counter_beholder` / `counter_stone_colossus` | The counter-items, for the bosses they counter |
| `pedestals/secret` | The prize on a secret room's pedestal |
| `pots/classic` | Pots. These are entity tables (`"type": "minecraft:entity"`) |
| `blocks/mining_chest` | The Mining Chest block's own drop |

The Mining Chest's **contents** aren't a loot table; they're calculated from `mining_config`. See [Generation Config](Generation-Config#mining-chest-mining_configdefaultjson).

## Which table, where

**Generated rooms** use the theme's `chest_loot_by_floor_index`, a weighted list per depth band:

```json
"chest_loot_by_floor_index": [
  { "min_floor_index": 0, "loot_tables": [
      { "loot_table": "dungeons2:chests/classic_shallow", "weight": 9 },
      { "loot_table": "dungeons2:chests/classic_deep", "weight": 1 } ] },
  { "min_floor_index": 2, "loot_tables": [ ... ] },
  { "min_floor_index": 4, "loot_tables": [ ... ] }
]
```

A room scheme's `chests` slot can name its own instead. See the [Chests Slot](Chests-Slot). Tombs work the same way with `tomb_contents_by_floor_index`. See the [Tombs Slot](Tombs-Slot).

**Hand-built rooms** use a `dungeons2:chest_marker` block. Its `lootTable` NBT names the table; leave it out and the `dungeons2:chest` processor entry's weighted `loot_tables` decides. A processor can't tell which floor it's on, so a template that needs depth-appropriate loot names the table on the marker.

```
/data merge block ~ ~ ~ {lootTable:"dungeons2:chests/classic_deep"}
```

**The boss chest:** mark it `boss:1b`, and the boss room's processor list supplies `boss_loot_table` for the dungeon's size. Never name a `classic_boss_*` table on the marker, or a large dungeon pays out like a small one.

## Treasure2

With **Treasure2** installed, a chest marker carrying `treasure:1b` becomes a Treasure2 chest instead. Without Treasure2, it's an ordinary chest using its loot table.

## Mimics

A generated room's chest or prop can be a mimic: the slot's `mimic_chance` (0–1, default 0) swaps the container for a chest or barrel mimic at generation. A mimic's drops are the mob's own, not the loot table's. Authored chest markers are never mimics.

## Pots

Pots are **entities**, so their tables are entity tables. A generated room's `pots` slot names its table; a hand-built room uses a `dungeons2:pot_marker` with `lootTable` NBT. **A pot with no loot table shatters into nothing**, and the log says so with a `[D2-POT]` line. A pot's contents are rolled at generation.

## Tips

- An empty-looking chest in a saved template is correct: the template stores the **table**, and it's rolled when a player first opens the chest.
- Leave `LootTableSeed` off chests. A fixed seed makes every copy identical.
- Breaking a pot in creative mode drops nothing.
