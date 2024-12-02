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


## Setting the first mod  

In the modsTimeline, let's create our first event!  
We'll start with using the set function.
The set function works like this: "set(Beat, ModPercentage, ModName, Player)".  
"beat" refers to when the event will trigger. For example, if it's set to 4.5, then this function will trigger on beat 4.5!  
"modPercentage" refers to the percentage of the mod. Note that this is between 0 - 1. For example, a value of 1 will be 100%. A value of 0.3 is 30%. Note that you don't have to be limited to between 0 - 1, so you can do 2.5 for 250%  
"modName" refers to the name of the mod you want to alter, like "drunk" or "movex".  
"Player" refers to which player this event will target. By default, it'll target everyone. 1 refers to player 1 (or "boyfriend"), 2 refers to player 2 ("dad"), and any other numbers refer to custom playfields added by the modchart.  

So, for example: 'set(6, 1, "drunk")' will set the drunk modifier to 100% at beat 6!  
Another example will be 'set(14.5, 360, "rotatez", "1")' will set the rotatez modifier to 360 degrees at beat 14.5, ONLY for player 1 (boyfriend!).  
From this alone, you can start experimenting with what every mod does, and maybe try combining some mods to see what funky effects you can come up with!  

[Here is a list of all the modifiers available to use on the latest version!](https://github.com/Hazardous2468/What-In-The-Funkin/wiki/All-Modifiers!).

## But we want schmovment!

You may have noticed very quickly that this method just instantly sets the modifier to the new value! This is useful but ideally we want to use something that gives us more movement. Like a transition of sort...  
This is where the ease / tween function comes in (both refer to the same thing).

