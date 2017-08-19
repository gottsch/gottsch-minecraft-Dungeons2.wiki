A ***chestsheet*** is made up of three main components: *[items](#items)*, *[groups](#groups)*, and *[containers](#containers)*

## **items**
Registers all the mod items that can be used in dungeon chests.

### Simple items block:
    "items": {
      "bread": {
        "name": "minecraft:bread",
        "damage": 0
      },
      "wool": {
        "name": "minecraft:wool",
        "damage": 0
      },
      "torch": {
        "name": "minecraft:torch",
        "damage": 0
      }
    }

In this example, "bread", "wool", and "torch" are the aliases for the items that will be used throughout in the file.
* "name" - the id of the item or block.
* "damage" - the meta data of the item or block.

## **groups**
Organizes *[items](#items)* into "loot" groups that *[containers](#containers)* will randomly select from.

### Simple groups block:
    "groups": {
      "common_items": {
        "name": "common_items",
        "items": [
          {
            "ref": "bread",
            "chance": 80.0,
            "weight": 80.0,
            "num": {
              "min": 2.0,
              "max": 5.0
            },
            "order": 50.0
          },
          {
            "ref": "wool",
            "chance": 25.0,
            "weight": 25.0,
            "num": {
              "min": 1.0,
              "max": 3.0
            },
            "order": 51.0
          },
          {
            "ref": "torch",
            "chance": 50.0,
            "weight": 50.0,
            "num": {
              "min": 1.0,
              "max": 5.0
            },
            "order": 52.0
          }
        ]
      }
    }

Here, the three items - bread, wool and torch - are grouped together in a "common_items" groups.
* "ref" - the alias of the item (set earlier in the *[items](#items)* block).
* "chance" - the percent chance (probability) of the item being selected. More explanation how chance and weight are used below. 
* "weight" - the weight of the item. Used with weighted randomness. More explanation how chance and weight are used below. 
* "num" - the range of the stack size for this item.
* "order" - *note currenlty in use*
