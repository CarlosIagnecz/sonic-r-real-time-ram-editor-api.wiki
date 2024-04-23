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


### bitfield(name:string)
Function to return a bit string

Parameters:
- _name_: The address' name

### btst (num:ctype.u_short, bit:int, debug=False)
Function to test a bit in a short

Parameters:
- _num_: A ctype short to be checked
- _bit_: The index to get the value
- _debug_: When *True*, prints the binary inverted with the 'bit' place highlighted.

### plrInputTest (player:int, move, debug=False)
Function to test player input easely with the player number and move

Parameters:
- _player_: The player's number from 1 to 4
- _move_: A name or index from the Control Bitfield constants to test for
- _debug_: When *True*, prints the btst debug value.

## Sonic R RAM Addresses
Read the equivalents from [Sonic Retro](https://info.sonicretro.org/Sonic_R/Technical_information/Windows_PC)

Format:
**Sonic Retro** - API String

### Global variables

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
### Controls Bitfield
Use these in plrInputTest

- **LBrake** - "LBrake"
- **Camera** - "Camera"
- **RBrake** - "RBrake"
- **Spindash/Accelerate** - "Accel"
- **Jump** - "Jump"
- **Start** - "Start"
- **Up** - "Up"
- **Down** - "Down"
- **Left** - "Left"
- **Right** - "Right"
- **Spindash/Accelerate || Up** - "Foward"

### Player struct
Use these in the offset in conjuction with "pXData"

- **X Position** - pX
- **Y Position** - pY
- **Z Position** - pZ
- **YZ Rotation** - pYZ
- **XZ Rotation** - pXZ
- **XY Rotation** - pXY
- **Ring Count** - pRingCount
- **Animation Frame?** - pAnimFrame
- **X Position Mirror [???]** - pXmirror
- **Y Position Mirror [???]** - pYmirror
- **Z Position Mirror [???]** - pZmirror
- **X Speed** - pXspeed
- **Y Speed** - pYspeed
- **Z Speed** - pZspeed
- **Ground Height** - pGroundHeight
- **In Water?** - pInWater
- **Time Until Sink** - pSinkTime
- **Forwards Speed RO** - pMomentum
- **Distance on Track [?]** - pTrackDist
- **Lap 1 Time** - pLapTime1
- **Lap 2 Time** - pLapTime2
- **Lap 3 Time** - pLapTime3
- **Current Place (Center/Player)** - pPlace
- **Current Lap (Center/Player)** - pLap
- **Most Recent Item** - pItemIcon
- **Item Get Cooldown Time** - pItemCooldown
- **Water splash timer [?]** - pWaterSplashTimer
- **Depth into water** - pWaterDepth
- **Pressing Forward** - pPressFoward
- **Camera XZ Rotation** - pCamXZ
- **Ground Flag** - pGrndFlag
- **Tails/Knuckles flight mode** - pFlightMode
- **Time in air** - pMidAirTime
- **Current Animation** - pAnim
- **Animation Frame (??)** - pAniFrame
- **Loop Mode** - pLoopMode
- **Current Collision Layer** - pColideLayer
- **Above Geometry** - pAboveGeometry
- **Above Geometry Mirror** - pAboveGeometryMirror
- **Slope RX** - pSlopeRX
- **Slope Magnitude** - pSlopeMagnitude
- **Slope RZ** - pSlopeRZ
- **Loop ?** - pLoop
- **Loop XZ Pos** - pLoopXZPos
- **Loop Distance** - pLoopDist
- **Loop ?** - pLoop2
- **Loop XZ Momentum** - pLoopXZMom
- **Loop Momentum** - pLoopMom
- **Drift Direction?** - pDriftDir
- **Sound FX** - pSfx
- **Always 1** - pUnknown
- **Identity** - pId
- **AI Area Start** - pAI
- **Player Model** - pModel
- **Running Animation** - pRunAnim
- **Number of Balloons** - pBaloons
- **Last Balloon Timer?** - pLastBalTim