## Setting up the files for the mod
The first thing you will need is a custom mod in the mods folder. By default, if you look in the mods folder you will see a folder named "MOD TEMPLATE". Make a copy of this folder and rename it to whatever.
Now go inside that folder and drag and drop the song files into their respective folders. If you're new to this: Inst.ogg in 'songs', chart information goes into 'data/songs', etc. This wiki will not go over mod or chart creation for V-Slice (for now at least).
Now, in the data folder, you may have noticed a new folder which isn't usually there called "modchart". Inside will be a folder for you to rename to what the song name will. Inside that folder will be a modchart.lua file. This is where all the modcharting magic will occur!

Now load up the game and check to make sure your song is loading properly.

### Debugging scripts
If not already enabled, it is also highly recommended to also enable the debugging scripts to help with modchart creation!
Go to 'mods/_ModchartingDebugHelper' and open the displayDebug.hx file in whatever text editor you prefer. Change the values near the top of the script to your liking, then save and close it. Next go into hotkeys.hx and do the same for that as well (so you can have botplay and practice always default to on for example to avoid having to constantly replay sections or deal with the annoying constant miss sounds).

If all is done properly, you should be able to load into your newly added song, and also see the debugging information active.
NOTE: FlxText is cringe (the code responsible for displaying the text) so it leads to a really nasty memory leak. Only show the information when you need it!
A quick way to toggle the information is with CTRL+H which will toggle the visibility of each debug display. CTRL+M for toggling mod debug visibility, and CTRL+I for song information visibility.

### Common problems:
If your song is not appearing, you may need to add it to a "level" (what the game refers to as weeks). Have a look at the level.json in other mods / assets folder and just create a copy and use that.
Blah blah, WIP

