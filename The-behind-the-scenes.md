# Work in progress page

This fork of FNF adds two primary systems that work together to make everything shown here work:  
**The event manager, and the modchart system.**

All the files this fork adds can be found in `funkin/play/modchartSystem` (with the exception of **zSprite** and **zProjectSprite** being in `funkin/graphics` instead).

# Event Manager (`ModEventHandler.hx`)
The event manager consists of the following files: **ModTimeEvent.hx** and **ModEventHandler.hx**.  

The **ModTimeEvent** is a class which defines what an event can do, and all it's relevant information.  
![TimeEvent](https://github.com/user-attachments/assets/f29f8ca2-dd93-41f7-b58f-c7ce907e6afb)

Meanwhile, the ModEventHandler is the core of making sure everything runs smoothly.  
![eventhandlervariableinplaystate](https://github.com/user-attachments/assets/87def960-901a-4603-bb7f-4d5a54ef56e5)  
Created in PlayState, there is only 1 instance at a time and controls **all** the events this fork uses. This is not to be confused with the vanilla event system which uses events placed in the chart file.  
What makes this event handler different to vanilla is that this one can keep track of any tweens which get triggered through it and keeps all the events properly synced to the song, even if the player skips forwards or backwards in time.  
  
How this is achieved is it first collects all the events in advance. All these events are the ModTimeEvents mentioned earlier stored in an array which is sorted from first to last.  

From there, the handleEvents() function will loop through every event and if it hasn't been triggered yet, check if it does need to be triggered.  
If this event is something that takes place over time (e.g. add, ease, func_ease, etc), then it will get the tween that was created and add how many seconds have elapsed based on when it should have triggered. This is so that the tween can be properly positioned to the correct place, even if you jump to the middle of an tween that is going on (via time skipping or a lag spike).  

If for whatever reason, the manager detects we have gone back in time, then it will reset all the events back to being untriggered, trigger all the functions (triggerResetFuncs()) that need calling when a reset is done, and then the handleEvents() will be called to place everything back to where it should be.


# Modifier Manager (`ModHandler.hx`)
Every created instance of strumline.hx will contain it's own modifier manager! This class contains all the information and data for what modifiers are active and inactive.  
The strumline.hx has been modified quite a lot to position the notes either by vanilla FNF logic, or by using the ModHandler to figure out where the notes should be positioned.

**The math for every modifier can be found in `funkin/play/modchartSystem/modifiers`**
