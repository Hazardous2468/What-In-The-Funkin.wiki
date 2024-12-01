Inside the modchart lua file, you'll see two functions:

setUp() and modsTimeline()

![1](https://github.com/user-attachments/assets/34d8a04a-78f8-40ef-916b-c5e2042847a6)


The setUp() function is called when the song gets first loaded. This function isn't used often, it's mainly used for providing anything extra the modchart may need like additional players.
The modsTimeline() function is where all the magic occurs. This function is triggered after the setUp() function, and is retriggered every time you decide to quickly reload the mods.

