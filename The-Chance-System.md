# Chances

So let's say for example, you see this in a JSON file:

    "chance":[[15, 3], [30, 6], [60, 8]],

What the heck does this mean?

When you break it down, you get a list, with lists of two elements each in it.

    [
        [15, 3], 
        [30, 6], 
        [60, 8]
    ]

So far so good. So what do these lists mean?
* The first number indicates the chance of the object to spawn
* The second number indicates the floor it will spawn on

But it's a bit more complicated than that.

The chance of an item to spawn is relative to all of the other objects that could spawn on the level. 15 Doesn't mean 15% chance, it means that it will have 15 out of the sum of all chances to spawn on a level. So if we have two objects, `[15, 1]` and `[5, 1]` the chance of spawning will be 3/4ths of the time for the first, and 1/4th for the second.

In short, the higher the chance is, the more likely it will spawn.

so `[[15, 3], [30, 6], [60, 8]]` means that:
* at floor 3, the chance will be 15 out of all chances
* at floor 6, the chance will double
* at floor 8, the chance will double again

This object will be fairly common at floor 8, but not at floor 3.