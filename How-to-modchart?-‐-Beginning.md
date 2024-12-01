## What is a modifier?

Before we get started, it is important to first understand what a modifier is first.
In this fork, by default you should be able to press CTRL on freeplay. Doing so will open the meta modifiers menu which will allow you to apply modifiers onto any song. Give these modifiers a try and see what each of them do.

A modifier is something that modifies how the arrows move. For example, Drunk makes the notes sway from side to side on the x axis (horizontally), while Tipsy does something similar but on the y axis (vertically). Dizzy modifier makes the notes spin as they get to the receptors, and the flip modifier flips the arrows around so instead of "left down up right", you get "right up down left". Multiple modifiers can be enabled simultaneously, allowing for some interesting combinations and results.

Now, what a modchart does is enable and disable these modifiers at certain points in the song, often combining multiple mods together to create some wacky effects. This is what we'll be doing!

## The lua file

Inside the modchart lua file, you'll see two functions:

setUp() and modsTimeline()

![1](https://github.com/user-attachments/assets/34d8a04a-78f8-40ef-916b-c5e2042847a6)


The setUp() function is called when the song gets first loaded. This function isn't used often, it's mainly used for providing anything extra the modchart may need like additional players.
The modsTimeline() function is where all the magic occurs. This function is triggered after the setUp() function, and is retriggered every time you decide to quickly reload the mods.

For now, we'll be focusing on the modsTimeline().

