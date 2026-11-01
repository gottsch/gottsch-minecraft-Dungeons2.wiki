# Authoring Commands

## Generate a dungeon in front of you

```
/d2-generate ~ ~ ~
```

```
/d2-generate ~ ~ ~ medium 3 classic
```

The arguments are `<pos> [size] [floors] [motif]`, each requiring the ones before it:

- **size:** `small`, `medium` or `large`
- **floors:** 1–8
- **motif:** any motif, including one of your own

Leave an argument out and it's rolled. The dungeon is built through the real world-generation path, including the entrance and weathering, so what you see is what the world would make. **The chunks must be loaded**, so generate near you, and use fresh ground each time. The command prints the seed it used.

It's also the only way to see a motif other than `classic` today. See [Themes](Themes-(Motifs)).

## Useful game rules while you look

```
/gamerule doMobSpawning false
```

```
/gamerule mobGriefing false
```

The second stops a Minotaur smashing the room you're studying. Also handy: `/time set noon`, `/gamerule doDaylightCycle false` and `/effect give @s night_vision 99999 0 true`.

## Find things

```
/locate structure dungeons2:dungeon
```

The Mining Chest's position is logged once per dungeon at INFO, in a line containing `[D2-MINING] chest at`.

## Read what a block or entity is carrying

```
/data get block ~ ~ ~
```

This answers a chest, a marker or a spawner, before and after generation, because marker NBT uses the same key names as the finished block.

Pots are **entities**, so use `/data get entity`, with a selector that finds exactly one:

```
/data get entity @e[type=dungeonblocks:stone_pot,limit=1,sort=nearest]
```

Every pot near you at once:

```
/execute as @e[type=dungeonblocks:stone_pot,distance=..16] run data get entity @s LootTable
```

## Set up a marker

```
/give @s dungeons2:spawner_marker
```

```
/give @s dungeons2:chest_marker
```

```
/give @s dungeons2:pot_marker
```

```
/give @s dungeons2:sarcophagus_marker
```

Place chest and sarcophagus markers by hand, facing the way the chest should open or the tomb's head should lie. Then set their NBT, for example:

```
/data merge block ~ ~ ~ {mobSetName:"dungeons2:classic_undead",proximity:8.0d}
```

```
/data merge block ~ ~ ~ {lootTable:"dungeons2:chests/classic_deep"}
```

```
/data merge block ~ ~ ~ {lootTable:"dungeons2:pots/classic",minCount:1,maxCount:3,variants:[{entity:"dungeonblocks:stone_pot",weight:3}]}
```

Every key is on the marker pages: [Mob Sets and Spawners](Mob-Sets-and-Spawners), [Loot Tables](Loot-Tables), [Prefab Rooms and Templates](Prefab-Rooms-and-Templates#markers-for-contents).

## Monster scaling (Enemy Echelons API)

What difficulty a mob was given, and whether Dungeons2 scaled it:

```
/data get entity @e[type=!minecraft:player,limit=1,sort=nearest] ForgeCaps."eechelonsapi:level".level
```

```
/data get entity @e[type=!minecraft:player,limit=1,sort=nearest] ForgeData."dungeons2:echelonMotif"
```

Each scaled mob also writes a log line containing `[D2-ECHELON]`.

## Templates

```
/give @s minecraft:structure_block
```

```
/place template dungeons2:rooms/classic/15x21_hall_1
```

`/place template` drops a saved template from the jar without a dungeon around it. See [Prefab Rooms and Templates](Prefab-Rooms-and-Templates) for building them.

## Reading the log

Dungeons2 tags its log lines so you can search for them: `[D2-POT]`, `[D2-SPAWNER]`, `[D2-TOMB]`, `[D2-PITCH]`, `[D2-SPAN]`, `[D2-MINING]`, `[D2-ECHELON]`. Theme problems start with `motif '<name>':`.
