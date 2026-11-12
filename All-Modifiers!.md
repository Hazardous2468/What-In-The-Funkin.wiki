To access a submod, add "__" at the end of a mod name and then add the submod.  
For example: "drunk__speed" will allow you to control the speed submod of the drunk modifier.

To make any mod column-specific, add a "--" followed by a number between 0-3.  
For example: "drunk--3" will make the right column have the drunk modifier, all other columns will be unaffected.  

In the event of wanting to modify a submod of a lane specific modifier, you will do: "drunk--3__speed"  

## Every Modifier available (WIP)

### **SpeedMod**  

A multiplier on the song's scroll speed. Defaults to 1.0.  
![SpeedMod](https://github.com/user-attachments/assets/ce41ffab-1f5e-4eae-90b3-facfaf7ec99b)

  
  
### **DrawDistance**  
Controls the distance from the receptors the notes will spawn. This works as a multiplier from the base value... kind of
0 is the normal render distance, 1 is double, -1 is no render distance.  
### **DrawDistanceBack**  
Same thing as above but for when the notes go _past_ the receptors.  

### **Alpha, AlphaNote, AlphaHold, AlphaSplash, AlphaHoldCover**  
Controls the opacity of the notes.  
So a value of "1" will make the note completely invisible, with 0 being completely visible. Note that these values can stack. 

### **Stealth**  
Makes the notes fade out in a similar way to NotITG (with stealth glow)!  
Does not affect the strums. A value of 0.5 (50%) will make the notes pure white.  
Use the "noglow" submod to disable the stealth glow effect.  
Use the "stealthpastreceptors" submod to make this modifier still work past the receptors.  
![Stealth](https://github.com/user-attachments/assets/e1553a1d-2219-46db-b87a-79f6df3f65cb)


### **HoldStealth**  
Stealth only applied to the holds

### **StrumStealth**  
Stealth only applied to the strums.

### **Dark**  
Same as StrumStealth but without the stealth glow

### **StealthGlowRed, StealthGlowGreen, StealthGlowBlue**  
Control the color of the stealth glow effect! Goes from 0 - 1.  
So if you want a yellow glow, you would do:   
`StealthGlowRed - 1, StealthGlowGreen - 1, StealthGlowBlue - 0  `

### **Hidden**  
The notes fade out as they reach the receptors.  
Use the "noglow" submod to disable the stealth glow effect.  
Use the "start" submod to define where the effect starts in terms of distance away from the strums. Default value is 500.  
Use the "end" submod to define when the effect ends (when the notes fully fade out). Default value is 300.  
Use the "offset" submod to offset the entire effect, pushing it to happen earlier or later.  
Use the "stealthpastreceptors" submod to make this modifier still work past the receptors.  
![Hidden](https://github.com/user-attachments/assets/896b1771-0127-48d8-bb5f-beaae230b0e3)

### **Sudden**  
The notes start invisible, before suddenly fading in close to the receptors.
Use the "noglow" submod to disable the stealth glow effect.  
Use the "start" submod to define where the effect starts in terms of distance away from the strums. Default value is 500.  
Use the "end" submod to define when the effect ends (when the notes fully fade in). Default value is 300.  
Use the "offset" submod to offset the entire effect, pushing it to happen earlier or later.  
Use the "stealthpastreceptors" submod to make this modifier still work past the receptors.  
![Sudden](https://github.com/user-attachments/assets/b106128b-182f-4ccb-9e2e-f70a5efa709a)

### **Vanish**  
A combination of both Hidden and Sudden where the notes start visible, go invisible, then reappear right before the strums.  
Use the "noglow" submod to disable the stealth glow effect.  
Use the "start" submod to define where the effect starts in terms of distance away from the strums. Default value is 475.  
Use the "size" submod to define how quickly the notes fade in and out. Default value is 195.  
Use the "end" submod to define when the effect ends (when the notes fade back in). Default value is 125.  
Use the "offset" submod to offset the entire effect, pushing it to happen earlier or later.  
Use the "stealthpastreceptors" submod to make this modifier still work past the receptors.  
![Vanish](https://github.com/user-attachments/assets/afd98d57-a2b9-498a-8c58-267c77583bf0)


### **Blink**  
Notes appear and disappear automatically on the beat.  
Use the "noglow" submod to disable the stealth glow effect.  
Use the "speed" submod to control the speed of the effect.  
Use the "offset" submod to offset the entire effect, pushing it to happen earlier or later in beats.  
Use the "stealthpastreceptors" submod to make this modifier still work past the receptors.  

### **NoteRed, NoteGreen, NoteBlue, StrumRed, StrumGreen, StrumBlue**  
For tinting the notes or receptors.   
Values range between 0.0 - 1.0.  
So for example, using the noteRed modifier, a value of 1.0 means no change visually, but a value of 0.0 means removing all red from the note.   


### **Drunk, DrunkY, DrunkZ, DrunkAngle, DrunkAngleX, DrunkAngleY, DrunkScale, DrunkScaleX, DrunkScaleY, DrunkSkewX, DrunkSkewY**  
Makes the notes sway from side to side!  
Use the "speed" submod to change the speed of the effect. Default value is 1.  
Use the "mult" submod to change the period of the effect. Default value is 1  
Use the "desync" submod to change the timing desync between each column. Default value is 0.2  
Use the "offset" submod to add to the internal timer. Useful for slowing or speeding up the effect dynamically.    
Set the "timertype" submod to 1 to use beat time instead of song time.  
Set the "sine" submod to 1 to use sine instead of cosine.  
![DrunkX v2](https://github.com/user-attachments/assets/1a1e7e14-769f-4322-98c5-e2d159bb8639)


### **TanDrunk, TanDrunkY, TanDrunkZ, TanDrunkAngle, TanDrunkAngleX, TanDrunkAngleY, TanDrunkScale, TanDrunkScaleX, TanDrunkScaleY, TanDrunkSkewX, TanDrunkSkewY**  
Same as the drunk modifier but instead uses tangent for it's math.  
![TanDrunkX](https://github.com/user-attachments/assets/154cacf6-54de-41e7-8d1f-3f96f46e77b3)



### **Tipsy, TipsyX, TipsyZ, TipsyAngle, TipsyAngleX, TipsyAngleY, TipsyScale, TipsyScaleX, TipsyScaleY, TipsySkewX, TipsySkewY**  
Makes the receptors a bit tipsy (makes them move up and down)  
![Tipsy](https://github.com/user-attachments/assets/e39ec58f-f717-4e10-ae08-58cb8badee0c)

### **TanTipsy, TanTipsyX, TanTipsyZ, TanTipsyAngle, TanTipsyAngleX, TanTipsyAngleY, TanTisypScale, TanTipsyScaleX, TanTipsyScaleY**  
Same as tipsy, but uses tangent for it's math.  
![TanTipsy](https://github.com/user-attachments/assets/93b799e0-d162-4b63-a9d0-45e8e726f857)



### **WaveyX, WaveyY, WaveyZ, WaveyAngle, WaveyAngleX, WaveyAngleY, WaveyScale, WaveyScaleX, WaveyScaleY, WaveySkewX, WaveySkewY**  
Makes the strums move like a wave. Similar to drunk but doesn't apply to the notes.  
Use the "speed" submod to change the speed of the effect. Default value is 1   
Use the "desync" submod to change the timing desync between each column.  Default value is 0.2    
Use the "time_add" submod to add to the internal timer. Useful for slowing or speeding up the effect dynamically. Default value is 0     
![WaveyX](https://github.com/user-attachments/assets/9acda721-ee0a-4400-b717-6022cf3bb351)


### **TanWaveyX, TanWaveyY, TanWaveyZ, TanWaveyAngle, TanWaveyAngleX, TanWaveyAngleY, TanWaveyScale, TanWaveyScaleX, TanWaveyScaleY, TanWaveySkewX, TanWaveySkewY**  
Same as the Wavey modifiers but uses tangent instead.


### **Beat, BeatY, BeatZ, BeatAngle, BeatAngleX, BeatAngleY, BeatScale, BeatScaleX, BeatScaleY, BeatSpeed, BeatSkewX, BeatSkewY**  
The notes shuffle on every beat!  
Use the "speed" submod to control how fast the notes will shuffle (1 is every beat (default), 2 is every half beat, 0.5 is every 2 beats, etc) Default value is 1.  
Use the "mult" submod to control the amplitude of the effect? Default value is 1.  
Use the "offset" submod to control the timing offset, based in beats. For example, if you want the effect to occur every 2nd beat, you can use the speed submod at a value of 0.5 (every 2 beats), and then add an offset of 1 (every 2nd beat). Default value is 0.  
Set "alternate" submod to 0 to prevent it alternating from side to side on every beat (so it only bounces in one direction).  
Set the "altCurPos" submod to 1 to change which type of curPos to use in it's math.   
Use the "accel" and "total" submods to fine tune the movement of this modifier. Defaults are "0.2" and "0.5".
![Beat](https://github.com/user-attachments/assets/f35054ff-8a17-44ad-b54f-d24d0475e4ce)



### **Bumpy, BumpyX, BumpyY, BumpyAngle, BumpyAngleX, BumpyAngleY, BumpyScale, BumpyScaleX, BumpyScaleY, BumpySkewX, BumpySkewY, BumpySpeed**   
A modifier that makes the notes take a more bumpy path towards the receptors. Basically a sine-wave motion.  
Use the "mult" submod to control the period of the effect.  
Use the "offset" submod to offset the entire effect.  
Set the "altCurPos" submod to 1 to change which type of curPos to use in it's math.   
![Bumpy](https://github.com/user-attachments/assets/0627a603-6d21-4a4a-add9-7bace4e2f226)



### **CosBumpy, CosBumpyX, CosBumpyY, CosBumpyAngle, CosBumpyAngleX, CosBumpyAngleY, CosBumpyScale, CosBumpyScaleX, CosBumpyScaleY, CosBumpySkewX, CosBumpySkewY**  
Same as the Bumpy modifier but uses cosine instead of sine. Will also move the receptors.  

### **TanBumpy, TanBumpyX, TanBumpyY, TanBumpyAngle, TanBumpyAngleX, TanBumpyAngleY, TanBumpyScale, TanBumpyScaleX, TanBumpyScaleY, TanBumpySkewX, TanBumpySkewY**  
Same as the Bumpy modifier but uses tangent instead of sine.  

### **BounceX, BounceY, BounceZ, BounceAngle, BounceAngleX, BounceAngleY, BounceScale, BounceScaleX, BounceScaleY, BounceSkewX, BounceSkewY, BounceSpeed**  
Similar to the Bumpy modifier but instead the notes bounce. Basically a sine-wave motion but only positive values / cut in half (so it creates a bouncing effect).  
Use the "mult" submod to control the period.  
Use the "offset" submod to offset the entire effect.   
Set the "altCurPos" submod to 1 to change which type of curPos to use in it's math.   
![BounceX](https://github.com/user-attachments/assets/4c3ef7fc-4afb-4333-8a96-14bbd2bb27b1)

### **CosBounceX, CosBounceY, CosBounceZ, CosBounceAngle, CosBounceAngleX, CosBounceAngleY, CosBounceScale, CosBounceScaleX, CosBounceScaleY, CosBounceSkewX, CosBounceSkewY**  
Same as the Bounce modifier but uses cosine instead of sine.

### **TanBounceX, TanBounceY, TanBounceZ, TanBounceAngle, TanBounceAngleX, TanBounceAngleY, TanBounceScale, TanBounceSkewX, TanBounceSkewY**  
Same as the Bounce modifier but uses tangent instead of sine.

### **ZigZag, ZigZagY, ZizZagZ, ZizZagAngle, ZizZagAngleX, ZizZagAngleY, ZizZagScale, ZizZagScaleX, ZizZagScaleY, ZizZagSkewX, ZizZagSkewY, ZizZagSpeed**   
Makes the notes zigzag towards the receptors.  
Use the "mult" submod to control the period.  
Use the "offset" submod to offset the entire effect.  
![ZigZag_fixed](https://github.com/user-attachments/assets/e714cba3-34ea-49b6-8428-b3e0050b454c)



### **Saw, SawY, SawZ, SawAngle, SawAngleX, SawAngleY, SawScale, SawScaleX, SawScaleY, SawSkewX, SawSkewY, SawSpeed**  
Silly mod which makes the notes move towards the receptors in a sawtooth-wave motion.  
Use the "mult" submod to control the period.   
Use the "offset" submod to offset the entire effect.    
![SawX_fixed](https://github.com/user-attachments/assets/e62c30aa-83f9-46d6-b042-a8bffc37f1cd)



### **Square, SquareY, SquareZ, SqaureAngle, SqaureAngleX, SqaureAngleY, SquareScale, SquareScaleX, SquareScaleY, SquareSkewX, SquareSkewY, SqaureSpeed**  
Silly mod which makes the notes move towards the receptors in a square-wave motion.  
Use the "mult" submod to control the period.    
Use the "xoffset" and "yoffset" submod to control the wave offsets.  
![Square](https://github.com/user-attachments/assets/e20d5552-d67f-427c-9a56-1e7b0bd93bcf)


### **Digital, DigitalY, DigitalZ, DigitalAngle, DigitalAngleX, DigitalAngleY, DigitalScale, DigitalScaleX, DigitalScaleY, DigitalSkewX, DigitalSkewY, DigitalSpeed**  
Same as the bumpy modifier but with less resolution?  
Use the "mult" submod to control the period.    
Use the "steps" submod to control the resolution.  
Use the "offset" submod to offset the entire effect.  
![DigitalX](https://github.com/user-attachments/assets/19f6ce23-5568-4e1e-988d-d2209a6e1995)


### **SpiralX, SpiralY, SpiralZ, SpiralAngle, SpiralAngleX, SpiralAngleY, SpiralScale, SpiralScaleX, SpiralScaleY, SpiralSkewX, SpiralSkewY, SpiralSpeed**  
Makes the notes spiral towards the receptors, kind of.  
Use the "mult" submod to control the period.    
Use the "offset" submod to offset the entire effect.    
Set the "altcurpos" submod to 1 to change which type of curPos to use in it's math.  
Set the "cos" submod to 1 to make it use cosine instead of sine.  
![SpiralX](https://github.com/user-attachments/assets/8e37a31e-2e96-46e0-866b-1a866f8c2a8a)


### **SpiralCosX, SpiralCosY, SpiralCosZ, SpiralCosAngle, SpiralCosAngleX, SpiralCosAngleY, SpiralCosScale, SpiralCosScaleX, SpiralCosScaleY, SpiralCosSkewX, SpiralCosSkewY, SpiralCosSpeed**  
Same as the Spiral Mod but uses cosine instead of sine. Very useful to use alongside the regular sine variant to create a true spiral!  



### **Tornado, TornadoY, TornadoZ, TornadoScale, TornadoScaleX, TornadoScaleY, TornadoAngle, TornadoAngleX, TornadoAngleY**  
Makes the notes approach the receptors in a tornado like fashion?  
Use the "speed" submod to control it's speed / mult / amplitude? Default value is 3.    
Use the "offset" submod to offset the entire effect.    
![Tornado](https://github.com/user-attachments/assets/5334048c-fdc4-4a89-a74b-1a55fc33d1a8)


### **TanTornado, TanTornadoY, TanTornadoZ, TanTornadoScale, TanTornadoAngle**    
Same as the regular Tornado modifier but uses tangent instead.  

### **LinearX, LinearY, LinearZ, LinearAngle, LinearScale, LinearScaleX, LinearScaleY, LinearSkewX, LinearSkewY, LinearSpeed**  
Uses the note's current distance from the receptors for it's math.   
LinearY set to 1 is a useful way of removing the default scroll of the notes for example.     
Use the "offset" submod to offset the entire effect.    
Set the "altcurpos" submod to 1 to change which type of curPos to use in it's math.  
![LinearXZ](https://github.com/user-attachments/assets/b71649a1-a4f3-4d49-bd9f-ab0dd4801c3d)


### **CircX, CircY, CircZ, CircAngle, CircAngleX, CircAngleY, CircScale, CircScaleX, CircScaleY, CircSkewX, CircScaleY, CircSpeed**
Similar to the linear mod but adds a bit of multiplication onto the math, curving it.   
Use the "offset" submod to offset the entire effect.    
Set the "altcurpos" submod to 1 to change which type of curPos to use in it's math.  
![CircXZ](https://github.com/user-attachments/assets/1c4c86be-7c34-4dfe-97a9-a44e1b32008c)


### **ParabolaX, ParabolaY, ParabolaZ, ParabolaAngle, ParabolaAngleX, ParabolaAngleY, ParabolaScale, ParabolaScaleX, ParabolaScaleY, ParabolaSkewX, ParabolaSkewY**
Use the "offset" submod to offset the entire effect.    
Set the "altcurpos" submod to 1 to change which type of curPos to use in it's math.  
<img width="730" height="677" alt="ParabolaX" src="https://github.com/user-attachments/assets/2f9c36f3-0557-475c-8fb2-0a683e376e56" />


### **CubicX, CubicY, CubicZ, CubicAngle, CubicAngleX, CubicAngleY, CubicScale, CubicScaleX, CubicScaleY, CubicSkewX, CubicSkewY**
Use the "offset" submod to offset the entire effect.    
Set the "altcurpos" submod to 1 to change which type of curPos to use in it's math.  
<img width="730" height="677" alt="CubicX" src="https://github.com/user-attachments/assets/6a6faa5c-a85f-4809-9314-2d2399eeaf23" />


### **AsymptoteX, AsymptoteY, AsymptoteZ, AsymptoteAngle, AsymptoteAngleX, AsymptoteAngleY, AsymptoteScale, AsymptoteScaleX, AsymptoteScaleY, AsymptoteSkewX, AsymptoteSkewY**
Use the "offset" submod to offset the entire effect.   
Use the "doLaneOffset" submod to change how the effect interacts with arrow direction.   
Use the "magnitude" submod to change the size of the effect.   
Set the "altcurpos" submod to 1 to change which type of curPos to use in it's math.  
<img width="540" height="452" alt="Asymptote" src="https://github.com/user-attachments/assets/4abf4e0d-cc66-442b-b835-19058e70c8a4" />



### **Attenuate, AttenuateY, AttenuateZ, AttenuateAngle, AttenuateAngleX, AttenuateAngleY, AttenuateScale, AttenuateScaleX, AttenuateScaleY, AttenuateSkewX, AttenuateSkewY**  
Notes curve away from the center.  
Use the "offset" submod to offset the entire effect.    
Set the "altCurPos" submod to 1 to change which type of curPos to use in it's math.   
![Attenuate](https://github.com/user-attachments/assets/9cc531c1-b359-4eec-b589-b05c4b4dad6a)

### **HourGlass, HourGlassY, HourGlassZ, HourGlassAngleX, HourGlassAngleY, HourGlassAngleZ, HourGlassSkewX, HourGlassSkewY, HourGlassScale, HourGlassScaleX, HourGlassScaleY**  
A modifier which acts as a sort of hybrid between sudden and flip. The arrows start flipped before correcting themselves right before the strums.  
Uses the same submods as Sudden.  
![HourGlassX](https://github.com/user-attachments/assets/813c0dfe-de59-4224-966e-b52cb8e03f05)

### **Scale, ScaleX, ScaleY, ScaleZ, ScaleStrum, ScaleStrumX, ScaleStrumY, ScaleNote, ScaleNoteX, ScaleNoteY, ScaleHold**  
Controls the scale of the notes! Bigger value means bigger notes!   

### **Tiny, TinyX, TinyY, TinyZ**  
Makes the notes smaller. Value of 1 will *always* try to make the notes at 0 scale.  
Negative values can be used to make the notes bigger!  

**Comparison between Tiny and Scale modifier (Tiny on Left, Scale on right):**   
![TINY VS SCALE](https://github.com/user-attachments/assets/7b018889-8622-48d2-9950-5639b12c3c31)


### **TinyStrum, TinyStrumX, TinyStrumY, TinyStrumZ**  
Same as tiny modifier but for the strums only.

### **TinyNote, TinyNoteX, TinyNoteY, TinyNoteZ**  
Same as tiny modifier but for the notes only.

### **TinyHold**  
Same as tiny modifier but for the holds only.


### **Mini**  
Shrinks the receptors.  
A value of 1.0 (100%) means half the size.  
![Mini](https://github.com/user-attachments/assets/fac92754-04c6-4477-b4f9-ab935b93e7bd)


### **Zoom, ZoomX, ZoomY**  
Control the zoom amount of the entire playfield! Defaults to a value of 1.0 (100%).  
Use the offset submods to control the zoom point.  
![Zoom](https://github.com/user-attachments/assets/5bd0f739-489e-4c10-a780-c999c4dd01cb)



### **SkewX, SkewY** 
Skews the entire playfield!  
Note that 3D mode is required for it to be accurate.  
![skew playfield](https://github.com/user-attachments/assets/4cb9a764-6307-4aec-9768-d7320fb472a6)


### **NoteSkewX, NoteSkewY, StrumSkewX, StrumSkewY**  
Makes the notes skew!  
![NoteSkew](https://github.com/user-attachments/assets/5ecdac94-aff4-4166-adb4-862e2a984c5d)


### **Dizzy, Dizzy2**  
Makes the arrows spin on the z axis as they approach the receptors.  
![Dizzy](https://github.com/user-attachments/assets/59e3f6f1-ef06-4416-89a2-6e8b10bc82e7)


### **Roll, Roll2**  
Makes the arrows spin on the x axis as they approach the receptors.  
Best used with 3D mod for accurate rotations.   
![Roll](https://github.com/user-attachments/assets/34b17624-62ac-45a3-aebe-f690c688133e)


### **Twirl, Twirl2**  
Makes the arrows spin on the y axis as they approach the receptors.  
Best used with 3D mod for accurate rotations.  
![Twirl](https://github.com/user-attachments/assets/55d52e6e-5cd9-41b0-93eb-aef7b4910bec)


### **Confusion**  
Makes the strums spin constantly!  
Works like: `notes.angle = songPosition`   
![Confusion](https://github.com/user-attachments/assets/dc36e89d-5ac2-4178-8a5a-cdd9e880ae9e)

### **AngleX, AngleY, AngleZ**  
Rotates the strums by this modifiers value.  
Mod value is in degrees, so AngleZ set to 180 will rotate the arrows 180 degrees (upside down).  
To have proper rotation on the Y and X axis, use the 3D modifier.
Note that in versions before v0.8.0a, this modifier didn't exist, and confusion offset mods where in degrees instead.   
<img width="666" height="708" alt="Angle" src="https://github.com/user-attachments/assets/8c4864f5-2214-4148-b89e-b6f4f5cceeb3" />


### **NotesAngleX, NotesAngleY, NotesAngleZ**  
Same as the the regular Angle mods, but instead is only applied to the notes. Useful for making the strums spin without screwing up arrow direction.  


### **ConfusionXOffset, ConfusionYOffset, ConfusionZOffset**  
Does the same thing as the angle mod above but is in radians instead of degrees! 

### **NotesConfusionXOffset, NotesConfusionYOffset, NotesConfusionZOffset**  
Same as the ConfusionOffset mods, but instead is only applied to the notes. Useful for making the strums spin without screwing up arrow direction.  


### **RotateX, RotateY, RotateZ**  
Rotates the playfield! Value is in degrees  
Use the "offset_x" and "offset_y" and "offset_z" submods to move the point of rotation.   
![Rotate modifiers](https://github.com/user-attachments/assets/4c8aac02-aab0-45f1-81b1-d48cdb79d36c)


### **StrumRotateX, StrumRotateY, StrumRotateZ**  
Same as the Rotate modifiers, but without rotating the incoming direction of the notes.  
![StrumRotate modifiers](https://github.com/user-attachments/assets/ae09135f-a642-41e7-983f-97b0853df9b4)


### **NotesRotateX, NotesRotateY, NotesRotateZ**  
Same as the Rotate modifiers, but without rotating the strums (only rotates the incoming direction of the notes). Can look kinda funky.

### **RotatingX, RotatingY, RotatingZ**  
An experimental modifier that applies the rotate math based on the note's curPos.


### **Orient, OrientX, OrientY, Orient2, OrientX2, OrientY2**  
The arrows will face towards the direction of travel!  
The orient2 variant instead relies on the notes previous location instead of sampling the mod math (more optimized at the cost of less accurate).  
![orient](https://github.com/user-attachments/assets/c67b8bf8-b190-4222-90b8-06c905290f8e)



### **Reverse**  
Changes the scroll direction of the notes!  
So Upscroll becomes downscroll, and vice versa!  
![Reverse](https://github.com/user-attachments/assets/226386fc-7d60-48b7-a4f0-51ab36c23ec8)


### **Invert**  
[Left Down Up Right] will become [Down Left Right Up]   
![Invert](https://github.com/user-attachments/assets/73499fcb-5594-434d-ab22-bfac3f1697da)

### **Flip**  
[Left Down Up Right] will become [Right Up Down Left]   
![Flip](https://github.com/user-attachments/assets/1c184519-565c-488a-9a70-df9405b9599b)

### **VideoGames**  
[Left Down Up Right] will become [Left Up Down Right]   
![VideoGames](https://github.com/user-attachments/assets/f8077877-3ed5-4120-a0d7-df2cf207bda7)



### **Blacksphere, BlacksphereFlip**  
Makes the receptors spin around one another! Mod value is in degrees.  
Set the "variant" submod to 1 to use the cross variant instead of the alternate variant (the default).  
Use the "speedeffect" submod to control how the spinning effects the scroll speed. By default is set to 1 and is used to try and keep the arrows properly aligned on the y axis.  
![BlackSphere](https://github.com/user-attachments/assets/a7fc9621-b4f4-41e6-bffe-9f600a258017)


### **Centered**  
Moves the strums towards the center, so a value of 1 means the notes are at the center of the screen.  
![Centered](https://github.com/user-attachments/assets/f1448e37-44d4-47d1-b4c6-8a21d845464b)


### **CenterNotes**  


### **CenterX**  
Moves the strums towards the center of the screen on the x axis instead of the y axis.

### **Drive**  
Applies the same math responsible for how the notes scroll to the receptors, onto the receptors!  
Feed it the correct value and you can create a driven drop! (The effect where the receptors approach the notes instead of the notes approaching the receptors)

### **Drive2**
Same as drive, but instead follows the path the notes take instead of going straight up.

### **Jump**
Automatically does a driven drop which resets on every beat.  
Use the "beat" submod to control how many beats to wait till resetting. Defaults to 1.   
Use the "offset" submod to offset the timings. Defaults to 0  
Use the "reversable" submod to control whether the reverse modifier will affect this modifier. Defaults to 1.   
![Jump](https://github.com/user-attachments/assets/5c7234c3-51d8-484a-a6e4-e7b0047acc79)


### **X, Y, YD, Z**  
Moves the strums around in each axis. 
YD is automatically multiplied by -1 for downscroll so it's useful to use over MoveY for supporting both scroll directions.  
Note that these modifiers are applied after rotation mods. 

### **MoveX, MoveY, MoveYD, MoveZ**  
Moves the strums around in each axis. The difference being is that this movement uses the size of the arrows so setting "MoveX" to a value of 1 means moving the note to the right a whole arrow.
MoveYD is automatically multiplied by -1 for downscroll so it's useful to use over MoveY for supporting both scroll directions.

### **Snap, SnapX, SnapY, SnapZ, SnapAngle**  
Makes the position snap to the nearest value?

### **SnapStrum, SnapStrumX, SnapStrumY, SnapStrumZ**  
Same as the Snap modifier but only for the strums.


### **Brake**  
The notes slow down as they approach the receptors.  
![Brake](https://github.com/user-attachments/assets/5a58bec3-edab-405f-aae5-4f2f3741af91)

### **Boost**  
The notes speed up as they approach the receptors.  
The "start" submod controls when the effect starts.  
![Boostv2](https://github.com/user-attachments/assets/cb5b576d-dc1d-4774-acce-4ea0d68c1fd3)

### **Old Boost**  
The notes speed up as they approach the receptors.  
This version uses the old math used in earlier versions of WITF.  
![Boost](https://github.com/user-attachments/assets/e90e438a-ad24-4ee5-8de9-8383b22b9c1e)

### **Wave**  
The notes slow down and speed up as they approach the receptors.  
Use the "offset" submod to offset the effect. Default is 0.    
Use the "mult" submod to control the effect's period. Default is 1.      
![Wave](https://github.com/user-attachments/assets/25f9ae89-522d-4c20-b642-fee256e32c2b)


### **Old Wave**  
The notes slow down and speed up as they approach the receptors.  
This version uses the old math used in earlier versions of WITF. Main difference being that the effect intensified the further away the notes were.  
Use the "mult" submod to control the effect's period. Default is 1.      

### **Expand**  
The scroll speed slows down and speeds up based on beat time.  
Use the "speed" submod to control how fast the effect is. Defaults to 1.  
![Expand](https://github.com/user-attachments/assets/d3aa8bc4-1061-4b78-aa1a-296e9167d45d)



### **SpiralHolds**  
Makes the holds face the direction of travel. Useful for when a hold is coming from the side. Will also make the hold cover face towards the hold.  
![SpiralHolds](https://github.com/user-attachments/assets/98f6e924-38cf-4f14-9409-1df4dd408a8d)


### **LongHolds**  
Visually extends the length of the holds.

### **StraightHolds**  
Makes the holds point completely straight on the vertical axis.

### **Grain**  
The value used to calculate the resolution of the holds. Higher values means lower resolution, and lower values make the holds more detailed.
Default value is 82.  
![Hold Grain](https://github.com/user-attachments/assets/41f7d23a-a835-41c2-81d4-2a68065a28d6)


### **zSort**  
Handles how Z Sorting is handled.  
-1: no zSort  
0: Default z sorting  
1: Adds every sprite to one big group which is then sorted (Allows for stacked playfields to be sorted properly)  
This mod which can only be used by player 1.  
Note: The z sorting method used may not be perfect when enabled. As such, you can use the following PlayState variables to fine tune how each note type is handled:   
<img width="799" height="244" alt="zsort vars" src="https://github.com/user-attachments/assets/560b0ade-cf2e-487c-b84b-e3f56537ff59" />


### **3D**  
Enables the 3D renderer for notes, allowing them to properly rotate in 3D!

### **Cull, CullStrum, CullNote, CullSustain, cullpath**  
Defines the culling behavior to use while in 3D mode.  
0: No culling.  
1: Cull Back faces.  
2: Front face will always show.  
-1: Cull Front faces.  
-2: Back face will always show.  

### **ArrowPath**  
Controls the opacity of the arrowpath.  
The arrowpath is like a sustain stuck at the receptors, used to visualize the path the notes take as they approach the receptors.  

### **ArrowPathWidth**  
Controls the width of the arrowpath.  
1 is the default value, making it the width of a regular hold, 2 is double the width of a regular hold.

### **ArrowPathLength**  
The length of the arrowpath in MS

### **ArrowPathBackLength**  
The length of the arrowpath in MS going BACKWARDS.

### **ArrowPathRed, ArrowPathGreen, ArrowPathBlue**  
Color the arrowpath!  
Values are between 0-1, like stealth glow coloring.

### **ArrowPathGrain**  
Same as the grain modifier but for the arrowpath. Default is 90.

### **SpiralPaths**  
Same as the SpiralHolds modifier but for the arrowpath.

### **ArrowPathStraightHolds**  
Same as the StraightHolds modifier but for the arrowpath.

### **ArrowPath_NotITG**  
Changes the arrowpath to use drawLines instead of a hold. Not recommended as this method nukes performance.  
Currently deprecated.  

### **CustomPath**  
A modifier which allows you to use your own custom path!  
See the dedicated help page for CustomPath for more information.  

### **OldCustomPath**  
A modifier which allows you to use your own custom path!  
This is the old version for legacy support.
See the dedicated help page for CustomPath for more information.  


### **Cosecant**  
When enabled, will replace all instances of Tan with Cosecant instead.  

### **sinClip, cosClip, tanClip**  
Controls the clipping of their respective waves when used in math.  

### **sinOffset, cosOffset, cosecantOffset**  
Controls the offset of their respective waves when used in math.  


***

### **DebugX, DebugY**  
Control the position of the mod debug information.

### **DebugAlpha**  
Controls the alpha of the debug text, with 1 making the debug text be fully hidden.  
When hidden, will prevent the text from updating so use this to hide the text instead of moving it off screen for performance!

### **DebugShowZeroValueMods**  
When enabled, will display all the modifiers regardless if they're active or not.

### **DebugShowSubMods**  
When enabled, every modifier will also display their submodifiers.

### **DebugShowExtra**  
When enabled, shows some additional mods that are otherwise not shown in the modifier list such as Grain, DebugX, etc

### **DebugShowLaneMods**  
When enabled, will show lane specific modifiers.

### **DebugShowAll**  
When enabled, show EVERYTHING!

### **NoteOffsetX, NoteOffsetY, NoteOffsetZ, HoldOffsetX, HoldOffsetY, HoldOffsetZ, StrumOffsetX, StrumOffsetY, StrumOffsetZ, ArrowpathOffsetX, ArrowpathOffsetY, ArrowpathOffsetZ**  
Useful for patching small visual bugs.  
Moves the target in pixels.

### **OldStealthHolds**  
Use this modifier to swap to the old way holds were handled with stealth mods (appearing all as one!)  

### **AntiNegativeScale**  
When this modifier is enabled, will make the scale of the notes impossible to go negative.  

### **PerspectiveOffsetX, PerspectiveOffsetY**  
Offsets where the "center" is for the perspective math.  


### **MathCutOff**
When the arrow's distance is greater then this number, it will not calculate any modifier math.  
Very useful for optimization, especially with very long holds!  
By default, is set to 0 (meaning this optimization is disabled)  

### **NoHoldMathShortcut**  
Disables a small optimization with holds. You shouldn't really need this mod tbh lol  

### **Old3DHolds**  
Use the old way holds handled 3D render mode... where they didn't and just used the scale trick to fake it instead.

### **CosecantX, CosecantY, CosecantZ, CosecantAngle, CosecantScale, CosecantScaleX, CosecantScaleY, CosecantSkewX, CosecantSkewY**  
It's TanDrunk but alternates from side to side!  
These modifiers are obsolete due to the existence of the Cosecant modifier.

### **InvertModValues**
