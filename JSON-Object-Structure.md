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

As you can see, the name of the object must equal the id.
You can give the item customizable features such as the character (char) and the color (color). Type must be item for all usable items. The effect of this item is a healing effect or "heal", which is essentially just a flag that says a certain function must be called when the item is used.

Here is another item

    "katana": {
        "name": "katana",
        "id": "katana",
        "char": "/",
        "color": "sky",
        "chance":[[15, 1]],
        "type": "equipment",
        "subtype": "weapon",
        "attack_msg": "strikes with the power of flowing water",
        "slot": "right hand",
        "power": 2,
        "defense": 0,
        "hp": 0,
        "mana": 0
    },

This is different because it's an equipment type. Equipments are what you might think, an equipable item. Equipments cannot be usable, keep note. Equipments also can give bonuses to player stats such as defense, hp, mana, and power. This katana gives a bonus to power, because it's a weapon. The slot is where the armor will be equipped to, for example the leg or arm or hand. 'attack_msg' is a tag only for equipments with weapon subtypes. attack_msg changes the default message when player attacks things.

## Monster

Here is a basic enemy, a 'silver elite'

    "silverelite": {
        "name": "silver elite",
        "id":"silverelite",
        "char": "S",
        "color": "silver",
        "chance":[[15, 1]],
	"hp":20,
	"defense":1,
	"power":5,
	"xp":35,
        "mana":0,
	"death_func":"normal",
        "attack_msg":"",
        "ai": "normal"
    },

Monsters have names, ids, chars, colors, just like items but also have mana values for spellcasting (not implemented), ai types, and a death function. They also have stats identical to the player. This enemy has 20 HP and gives 35 XP on death. "death_func" chooses a death function to call when the monster dies, and "ai" is the starting ai type. 'attack_msg' changes the message when the enemy attacks the player, much like the 'attack_msg' tag of weapons.