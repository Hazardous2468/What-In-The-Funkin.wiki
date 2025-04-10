# Work in progress page

This fork of FNF adds two primary systems that work together to make everything shown here work:  
**The event manager, and the modchart system.**

All the files this fork adds can be found in **funkin/play/modchartSystem** (with the exception of **zSprite** and **zProjectSprite** being in graphics instead).

# Event Manager
The event manager consists of the following files: **ModTimeEvent.hx** and **ModEventHandler.hx**.  

The **ModTimeEvent** is a class which defines what an event can do, and all it's relevant information.  
![TimeEvent](https://github.com/user-attachments/assets/f29f8ca2-dd93-41f7-b58f-c7ce907e6afb)

Meanwhile, the ModEventHandler is the core of making sure everything runs smoothly.  
![eventhandlervariableinplaystate](https://github.com/user-attachments/assets/87def960-901a-4603-bb7f-4d5a54ef56e5)  
Created in PlayState, there is only 1 instance at a time and controls **all** the events this fork uses. This is not to be confused with the vanilla event system which uses events placed in the chart file.  
What makes this event handler different to vanilla is that this one can keep track of any tweens which get triggered through it and keeps all the events properly synced to the song, even if the player skips forwards or backwards in time.  
  
How this is achieved is it first collects all the events in advance. All these events are the ModTimeEvents mentioned earlier and are then ordered from first to last and stored in an array.  


