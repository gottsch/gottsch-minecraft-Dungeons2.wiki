# Room Scheme Slots

A [room scheme](Room-Schemes) draws through its **slots**. Each one is optional, and each can hold one treatment or a weighted list of options, with its own size and depth gates.

## Surfaces

| Slot | Draws |
|---|---|
| [Floor](Floor-Slot) | Patterns in the walking surface: borders, checkerboards, paths, layered with `composite` |
| [Wall](Wall-Slot) | Courses, pilasters, panels, arcades, door jambs, a buried-wall gradient |
| [Ceiling](Ceiling-Slot) | Coffers, beams, bosses, hanging and rising vaults, a lit oculus |

## The room's volume

| Slot | Draws |
|---|---|
| [Pillars](Pillars-Slot) | Free-standing columns: grid, colonnade, quartet, single pier |
| [Platforms](Platforms-Slot) | Daises, with a brazier, chest or pots on top |
| [Partition](Partition-Slot) | A wall inside the room: a cell, a guard room |
| [Pit](Pit-Slot) | Below the floor: sunken courts, spike traps, false floors, grated sumps |
| [Hangings](Hangings-Slot) | Chandeliers, hooks and gibbets on chains |

## Contents

| Slot | Places |
|---|---|
| [Pots](Pots-Slot) | Breakable loot pots along the walls |
| [Props](Props-Slot) | Furniture: barrels, cauldrons, braziers |
| [Chests](Chests-Slot) | Loot chests, loot by depth, sometimes mimics |
| [Tombs](Tombs-Slot) | Sealed sarcophagi and coffins |
| [Spawners](Spawners-Slot) | Ambush spawners and spawner cages |
| [Secret](Secret-Slot) | Makes the room a secret room behind a hidden door |

## Combining slots

- Slots in one scheme **roll independently**. If two must agree (columns lining up with beams, a pier on a cross floor), write them as a separate scheme rather than as options.
- The game keeps most things apart for you: pots, props, chests, spawners and tombs avoid columns, daises, pits and partitions, and nothing blocks a doorway.
- **Don't combine `pit` with `pillars` or `platforms`.** Those two don't avoid dug cells.
- **Don't combine `pots` with a projecting wall course at the bottom row.**
- A secret room's walls shouldn't run trim across the doorway's rows.
