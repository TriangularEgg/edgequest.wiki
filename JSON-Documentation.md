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

    "gridbug": {
        "name": "grid bug",
        "id":"gridbug",
        "char": "o",
        "color": "lime",
        "chance":[[30, 1], [0, 3]],
      	"hp":15,
      	"defense":1,
      	"power":3,
      	"xp":10,
        "mana":0,
   	    "death_func":"normal",
        "attack_msg":"bugs",
        "ai": "normal"
    }

| JSON key      | Expected Value | Details                                                                           |
| ------------- |:--------------:| ---------------------------------------------------------------------------------:|
| name          | string         | Name of monster                                                                   |
| id            | string         | ID that monster is called in the JSON                                             |
| char          | char           | Character that the monster is drawn with on the screen                            |
| color         | color string   | String color that relates to a color in the dictionary in `settings.py`           |
| chance        | 2D list        | Each sublist is the [chance, floor] that the monster will spawn on                |
| hp            | int            | HP of the monster                                                                 |
| defense       | int            | Defense of the monster                                                            |
| power         | int            | Power of the monster                                                              |
| xp            | int            | Experience the monster yields for defeating                                       |
| mana          | int            | How much mana the monster has (unused as of now)                                  |
| death_func    | func string    | String that points to a specific function to be called on monster death           |
| attack_msg    | string         | String that says how the monster attacks, i.e. "Monster attack_msg player for..." |
| ai            | ai string      | String that points to a specific AI class                                         |

Here is an example monster with a talking AI from the monster JSON in `json/monsters.json`

    "kevin": {
        "name":"Kevin",
        "id":"kevin",
        "char":"@",
        "color": "lime",
      	"chance":[[1, 1]],
      	"hp":100,
      	"defense":4,
      	"power":2,
      	"xp":300,
        "mana":0,
      	"death_func":"talk",
        "death_talk":"I'll be back... swift-ly",
        "attack_msg":"Javas",
        "ai": "talk",
        "speech": [
            "Python is just a scripting language.",
            "If you made this game in Java, you could have real graphics",
            "If you want real graphics you have to use C",
            "...",
            "...",
            "...",
            "...",
            "...",
            "...",
            "...",
            "...",
            "..."
        ],
        "rate":60
    },

All JSON keys are the same as the basic monster, with a few new ones. AI should be set to `talk` if you want your monster to talk.

| JSON key      | Expected Value  | Details                                         |
| ------------- |:---------------:| -----------------------------------------------:|
| death_talk    | string          | String monster says on death                    |
| speech        | list of strings | Things the monster says depending on the rate   |
| rate          | int             | Rate at which the monster says things in speech |

Here is an example monster with a ranged and talking AI from the monster JSON in `json/monsters.json`

    "ct": {
        "name":"Counter-Terrorist",
        "id":"ct",
        "char":"@",
        "color": "ct_color",
        "chance":[[50, 5]],
        "hp":25,
        "defense":2,
        "power":6,
        "xp":50,
        "mana":0,
        "death_func":"normal",
        "attack_msg":"shoots",
        "ai": "rangedtalk",
        "speech": [
            "GO!",
            "Fire in the hole!",
            "I'm defusing the bomb!",
            "Smoke Out!",
            "I'm in Position",
            "Storm the Front"
        ],
        "rate":90
    },

All JSON keys are the same as the talking monster AI should be set to `rangedtalk` if you want your monster to talk and shoot from a distance.

## Items

Here is an example usable item from the item JSON in `json/item.json`

Here is an example equipment item from the item JSON in `json/item.json`

Here is an example firearm item from the item JSON in `json/item.json`