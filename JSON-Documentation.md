# JSON Overview

EdgeQuest uses JSON to store data for monsters, items, and colorschemes. The JSON is easy to modify, and can be tested easily either with the debug consoles for monsters and/or items and also the `CURRENT_THEME` value in `settings.py`.

## Colorschemes

Colorschemes are stored in `json/colors.json` and are interpreted in `settings/colors.py`

Here is an example JSON file for `colors.json`:

    { 

    "torchlight": {

        "highlight": {

            "wall": [130, 110, 50],

            "ground": [200, 180, 50]

        },

        "ground": {

            "light": [110, 109, 91],

            "dark": [33, 33, 33]

        },

        "wall": {

            "light": [128, 127, 98],

            "dark": [51, 51, 51]

        },

        "accent": {

            "light": "#e5e297"

        }

    },

    "erroneous": {}

    }

`torchlight` is the name of the theme that is defined in the `CURRENT_THEME` value, which is then interpreted by the `set_theme()` function in `colors.py`. The theme can be updated in the middle of the game as well. 
* Highlight colors are the colors of the mouse cursor
* Ground colors are the colors of the ground tiles
  * Light is for tiles that are in the FOV of the player
  * Dark is for tiles that are out of the FOV Range
* Wall colors are the colors of the wall tiles
  * Light is for tiles that are in the FOV of the player
  * Dark is for tiles that are out of the FOV Range
* Accent colors are for the wall decorations

The `erroneous` theme at the bottom is a test for the `colors.py` to set colors to the default. If you make changes, you can test the error handling with erroneous, or your theme (preferably you should test both, especially if you change code in `colors.py`)

## Monsters

Here is an example monster with a basic AI from the monster JSON in `json/monsters.json`

Here is an example monster with a talking AI from the monster JSON in `json/monsters.json`

Here is an example monster with a ranged and talking AI from the monster JSON in `json/monsters.json`

## Items

Here is an example usable item from the item JSON in `json/item.json`

Here is an example equipment item from the item JSON in `json/item.json`

Here is an example firearm item from the item JSON in `json/item.json`

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
|               |               |       |
|               |               |       |
|               |               |       |