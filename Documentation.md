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

## Variables
