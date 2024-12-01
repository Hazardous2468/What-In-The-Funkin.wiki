
To access a submod, add "__" at the end of a mod name and then add the submod.  
For example: "drunk__speed" will allow you to control the speed submod of the drunk modifier.

To make any mod column-specific, add a "--" followed by a number between 0-3.  
For example: "drunk--3" will make the right column have the drunk modifier, all other columns will be unaffected.  

In the event of wanting to modify a submod of a lane specific modifier, you will do: "drunk--3__speed"  

## Every Modifier available (WIP)

**SpeedMod**  

A multiplier on the song's scroll speed. Defaults to 1.0.  
  
  
**DrawDistance**  
Controls the distance from the receptors the notes will spawn. This works as a multiplier from the base value... kind of
0 is the normal render distance, 1 is double, -1 is no render distance.  
**DrawDistanceBack**  
Same thing as above but for when the notes go _past_ the receptors.  

**Alpha, AlphaNote, AlphaHold, AlphaSplash, AlphaHoldCover**  
Controls the opacity of the notes.


**Drunk,
DrunkY,
DrunkZ,
DrunkAngle,
DrunkScale,
DrunkScaleX,
DrunkScaleY,
DrunkSkewX,
DrunkSkewY**  
Makes the notes sway from side to side!  
Use the "speed" submod to change the speed of the effect.  
Use the "mult" submod to change the amplitude of the effect?  
Use the "desync" submod to change the timing desync between each column.  
Use the "time_add" submod to add to the internal timer. Useful for slowing or speeding up the effect dynamically.


**TanDrunk,
TanDrunkY,
TanDrunkZ,
TanDrunkAngle**  
Same as the drunk modifier but instead uses *TAN* for it's math.

**Tipsy, 
TipsyX, 
TipsyZ, 
TipsyAngle, 
TipsyScale, 
TipsySkewX, 
TipsySkewY**  
Makes the receptors a bit tipsy (makes them move up and down)  

**TanTipsy, 
TanTipsyX, 
TanTipsyZ, 
TanTipsyAngle, 
TanTipsyScale**  
Same as tipsy, but uses *TAN* for it's math.

**Beat,					
BeatY,
BeatZ,
BeatAngle,
BeatScale,
BeatScaleX,
BeatScaleY,
BeatSpeed,
BeatSkewX,
BeatSkewY**  
The notes shuffle on every beat!  
Use the "speed" submod to control how fast the notes will shuffle (1 is every beat (default), 2 is every half beat, 0.5 is every 2 beats, etc)
Use the "mult" submod to control the amplitude of the effect?
Use the "offset" submod to control the timing offset, based in beats. For example, if you want the effect to occur every 2nd beat, you can use the speed submod at a value of 0.5 (every 2 beats), and then add an offset of 1 (every 2nd beat).


**Invert**  
[Left Down Up Right] will become [Down Left Right Up]  

**Flip**  
[Left Down Up Right] will become [Down Left Right Up]  

**VideoGames**  
[Left Down Up Right] will become [Down Left Right Up]  




