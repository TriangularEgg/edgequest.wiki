# Object Structure

EdgeQuest interprets JSON files to create a numerous amount of monsters and enemies.
In case if you wanted to make your very own, here is the structure of some basic items and monsters.

## Item

Here's a basic 'mountain dew' item

    "mtndew": {
        "name": "mountain dew",
        "id": "mtndew",
        "char": "!",
        "color": "light_green",
        "chance": [[45, 1]],
        "type": "item",
        "effect": "heal"
    },

## Monster