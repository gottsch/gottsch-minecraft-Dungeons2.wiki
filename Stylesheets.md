A ***stylesheet*** is made up of three main components: *[layouts](#layouts)*, *[styles](#styles)*, and *[themes](#themes)*

# **layouts**
Assigns *[styles](#styles)* to all the design elements or **frames** that make up a dungeon room. The **frames** are all the different architectural components that a room may have, basic ones being floor, walls, and ceiling, to more advanced ones such as trim, pillars, cornices, plinths etc. 

### Default Layout:
    "layouts": {
      "default": {
		"useAll": false,
		"frames": {
			"PLINTH": {
				"style": "default-plinth"
			},
			"CROWN": {
				"style": "default-crown"
			},
			"TRIM": {
				"style": "default-trim"
			},
			"LADDER": {
				"style": "default-ladder"
			},
			"PILLAR": {
				"style": "default-pillar"
			},
			"COLUMN": {
				"style": "default-column"
			},
			"PILLAR_BASE": {
				"style": "default-pillar-base"
			},
			"PILASTER": {
				"style": "default-pilaster"
			},
			"COFFERED_CROSSBEAM": {
				"style": "default-coffered-crossbeam"
			},
			"BASE": {
				"style": "default-base"
			},
			"FLOOR": {
				"style": "default-floor"
			},
			"FLOOR_ALT": {
				"style": "default-floor-alt"
			},
			"PILLAR_CAPITAL": {
				"style": "default-pillar-capital"
			},
			"LADDER_PILLAR": {
				"style": "default-ladder-pillar"
			},
			"PARAPET": {
				"style": "default-parapet"
			},
			"WALL": {
				"style": "default-wall"
			},
			"WALL_BASE": {
				"style": "default-wall-base"
			},
			"WALL_CAPITAL": {
				"style": "default-wall-capital"
			},
			"COFFERED_MIDBEAM": {
				"style": "default-coffered-midbeam"
			},
			"PILASTER_CAPITAL": {
				"style": "default-pilaster-capital"
			},
			"MERLON": {
				"style": "default-merlon"
			},
			"GUTTER": {
				"style": "default-gutter"
			},
			"GRATE": {
				"style": "default-grate"
			},
			"WINDOW": {
				"style": "default-window"
			},
			"FACADE_SUPPORT": {
				"style": "default-wall"
			},
			"CEILING": {
				"style": "default-ceiling"
			},
			"PILASTER_BASE": {
				"style": "default-pilaster-base"
			},
			"CORNICE": {
				"style": "default-cornice"
			},
			"CAPITAL": {
				"style": "default-capital"
			}
		}
      }
    }
Here, "default" is the name of the layout. "default" is a special layout required by Dungeons2! and contains all possible frames.
* "ref" -
* "category" -
* "useAll" - 
* "frames" - 

Each **frame**
* "PLINTH", "CROWN", etc. - these are the keys/names of the frames.

# **styles**
[TODO]

# **themes**
[TODO]