# Compatibility

Dungeons2 3.0.0 runs on **Forge 1.20.1** (47 or later).

## Required

| Mod | Version | Why |
|---|---|---|
| [GottschCore](https://www.curseforge.com/minecraft/mc-mods/gottschcore) | 2.9.0+ | The shared library: the weathering processors, spawners and more |
| [DungeonBlocks](https://www.curseforge.com/minecraft/mc-mods/dungeonblocks) | 3.1.0+ | The blocks a dungeon is built and furnished from, including the pots, tombs, hidden doors and crumbling floors |
| [Gottsch's Monster Manual](https://www.curseforge.com/minecraft/mc-mods/gottschs-monster-manual) | 1.1.0+ | The monsters and bosses |

**Gottsch Books** is bundled inside the Dungeons2 jar, so there's nothing extra to install. It runs The Delver's Companion and the lore books.

## Optional

| Mod | Version | What it adds |
|---|---|---|
| [Treasure2](https://www.curseforge.com/minecraft/mc-mods/treasure2) | 4.1.0+ | The boss chest is filled by Treasure2 |
| Enemy Echelons API | 1.1.0+ | Dungeon monsters get stronger the deeper you go: more health, damage and armour, and more XP. Bosses are not scaled |

Enemy Echelons API is the library that **Stronger Mobs Below** is built on, so if you play with Stronger Mobs Below you already have it. Dungeons2 uses its own depth scaling, set by the dungeon's theme, rather than Stronger Mobs Below's height-based settings.

## Other mods

Dungeons are ordinary Minecraft structures, so mods that work with vanilla structures generally work with them too: `/locate`, structure maps and the like.

Dungeons replace the natural monster spawns inside them, so a mod that adds natural spawns to a biome won't add them inside a dungeon. Its monsters can still wander in from outside.
