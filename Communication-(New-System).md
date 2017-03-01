This page will hold information regarding communication between the GUI and the Embedded firmware. 

# Old System
## class variables
+ comPort - type:SerialPort , Purpose:
+ RecvBuffer - type: byte[], Initialized: byte[0xFFFF] , Purpose: 
+ RecvCurIndex - type: int, Initialized: 0 , Purpose: Holds the Index Value of the Buffer
+ PortOpen: type: Boolean

# New System

##serialPortSettings.cs 
This file was created so that we could store the settings for the system. It appears this code stores the settings for all the menus rather than just the serial port settings. I copied and pasted this code from the previous system as it appears that it would still work the same. But it didn't work initially saying that we could not use the library System.Windows.Forms because it did not exist. Did some research and it said we can add a reference in visual studio.
Fixed by: Right click on references in he solution tree, Add Reference, Select System.Windows.Forms in the Framework tab. 