A ***chestsheet*** is made up of three main components: *[items](#items)*, *[groups](#groups)*, and *[containers](#containers)*

# **items**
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
      "iron_chestplate": {
        "name": "minecraft:iron_chestplate",
        "damage": 0
      }
    }

In this example, "bread", "wool", "torch", and "iron_chestplate" are the aliases for the items that will be used throughout in the file.
* "name" - the Minecraft name of the item or block.
* "damage" - the meta data of the item or block.

# **groups**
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
      },
      "rare_items": {
        "name": "rare_items",
        "items": [
          {
            "ref": "iron_chestplate",
            "chance": 18.0,
            "weight": 18.0,
            "num": {
              "min": 1.0,
              "max": 1.0
            },
            "order": 35.0,
            "enchants": {
              "num": {
                "min": 1.0,
                "max": 2.0
              },
              "enchanments": []
            }
          }
        ]
      }
    }

Here, the thee items - bread, wool, and torch - are grouped together in a "common_items" groups. A second group "rare_items" contains only one item - "iron_chestplate".
### group properties
* "name" - the name of the group.
* "items" - a list of *[items](#items)* in the group.
### group > items properties
* "ref" - the alias of the item (set earlier in the *[items](#items)* block).
* "chance" - the percent chance (probability) of the item being selected. Explanation how *[chance and weight](#chance-and-weight)* are used below. 
* "weight" - the weight of the item. Used with weighted randomness. Explanation how *[chance and weight](#chance-and-weight)* are used below. 
* "num" - the range of the stack size for this item.
* "order" - **note currenlty in use**
* "enchants" - the enchantments an item may be given.
### group > items > enchants
* "num" - then range of the number of enchantments
* "enchanments" - **not implemented** (I am aware of the spelling error). this property would give an item a specific list of enchantments.

# **containers**
Defines containers and lists of *[groups](#items)* and *[items](#items)* that they can contain.

### Simple containers block:
    "containers": {
      "common_chest": {
        "name": "common_chest",
        "category": "common",
        "randomGroups": [
          {
            "ref": "common_items",
            "itemsFactor": 1.0,
            "chanceFactor": 1.0,
            "num": {
              "min": 3.0,
              "max": 5.0
            },
            "order": 100.0
          }
        ],
        "randomItems": [],
        "chance": 0.0,
        "weight": 50.0
      },
      "rare_chest": {
        "name": "rare_chest",
        "category": "rare",
        "randomGroups": [
          {
            "ref": "common_items",
            "itemsFactor": 2.0,
            "chanceFactor": 2.0,
            "num": {
              "min": 3.0,
              "max": 5.0
            },
            "order": 100.0
          },
          {
            "ref": "rare_items",
            "itemsFactor": 1.0,
            "chanceFactor": 1.0,
            "num": {
              "min": 1.0,
              "max": 1.0
            },
            "order": 100.0
          }
        ],
        "randomItems": [],
        "chance": 0.0,
        "weight": 50.0
      }
    }

Here, two containers (or chests) are defined - "common_chest" and "rare_chest".
### container properties
* "name" - the name of the container.
* "category" - the category of the container. Valid values are: *common*, *uncommon*, *rare*, *boss*, and *epic*.
* "randomGroups" - a list of *[groups](#groups)* from which *[items](#items)* are selected from.
* "randomItems" - a list of individually specified *[items](#items)* to select from.
* "chance" - **not currently in use** - the percent chance (probability) of the container being selected. 
* "weight" - the weight of the container. Used with weighted randomness.
### container > randomGroups properties
* "ref" - the alias/name of the group (set earlier in the *[groups](#groups)* block).
* "itemsFactor" - [TODO]
* "chanceFactor" - [TODO]
* "num" - [TODO]
* "order" - [TODO]
### container > randomItems properties
* see *[group > items properties](#group--items-properties)*

# Chance and Weight
[TODO]

# Explanation of Example
Using the above chestsheet a common_chest [TODO]