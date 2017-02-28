This page will hold information regarding communication between the GUI and the Embedded firmware. 

# Old System
## class variables
+ comPort - type:SerialPort , Purpose:
+ RecvBuffer - type: byte[], Initialized: byte[0xFFFF] , Purpose: 
+ RecvCurIndex - type: int, Initialized: 0 , Purpose: Holds the Index Value of the Buffer
+ PortOpen: type: Boolean

# New System