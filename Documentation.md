# Main Page

## Functions

### setType (typ:str, val)
Function to return a C variable based on a string and value, returns -1 if failed

Parameters:
- _typ_: A string that determines the type ('b' for byte, 'w' for word & 'dw' for dword)
- _val_: The value itself

### write (name:str, off:int, val)
Writes to Sonic R's VRAM based on a name

Parameters:
- _name_: The name of what the address' purpose
- _off_: Used for player data, offsets the address & changes data type if compatible
- _val_: The value to be written

### read (name, off, pv)
Reads a address in Sonic R's VRAM based on a name

Parameters:
- _name_: The name of what the address' purpose
- _off_: Used for player data, offsets the address & changes data type if compatible
- _pv_: If false returns the ctype, if true returns the python equivalent

## Sonic R RAM Addresses
Read the equivalents from [Sonic Retro](https://info.sonicretro.org/Sonic_R/Technical_information/Windows_PC)

Format:
**Sonic Retro** - API String

- **Windowed** - "windowed"
- **Render Mode** - "renderMode"
- **X Resolution** - "xResolution"
- **Y Resolution** - "yResolution"
- **No. of Game Windows** - "gameWindows"
- **2P HUD Split style** - "2pHudSplitStyle"
- **Model Count** - "modelCount"
- **Model Limb Count** - "modelLimbCount"
- **Model Vertex Count** - "modelVertexCount"
- **Model Polygon Count** - "modelPolyCount"
- **Model FrameCount** - "modelFrameCount"
- **Current Course** - "course"
- **Game Mode** - "gamemode"
- **Sum Of Emeralds Collected** - "emeraldSum"
- **Time Attack Submode** - "timeAttMode"
- **Music Volume** - "musicVolume"
- **Game Paused** - "gamePause"
- **Screen Transition Speed** - "ScrTransSpd"
- **Screen Transition Coverage (Maxes out before -255)** - "ScrTransCover"
- **Controls Bitfield** - (Split into 4) "controlBitfieldP1","controlBitfieldP2","controlBitfieldP3","controlBitfieldP4"
- **Options Screen Selection** - "verticalOption"
- **Main Menu Option** - "horizOption"
- **Horiz-Menu Screenpos Dest** - "horizOptionDest"
- **Weather** - "weather"
- **Time of Day** - "timeOfDay"
- **Texture Buffer Pointers** - "textureBufferPtrs" (Read/Write to pointer not dest)
- **Character lock array** - "charUnlockArray"
- **Player struct** - (Split into 5) "p1Data","p2Data","p3Data","p4Data","p5Data"

## Variables
