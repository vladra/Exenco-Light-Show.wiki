This is a list of the fixtures currently featured in the plugin as well as their current status. For each fixture I have listed the configurable options as well as the DMX channel assignments. This is mostly a copy of Exenco's wiki. 

# Beacon (WORKING IN 2.0.0)
Creates glass stack at specified location to display input colour via beacon. It does not create the beacon structure.

## Config

`OffBlock:String` - used to set block whenever beacon is turned off.

`Count:int` - used to set amount of blocks being used including the one specified in location.

## DMX Channel Assignments

Number of channels: 4

For the lazy: patch as an ETC 5-ch ColorSource PAR (IRGBS light), ignore 5th channel and use channels 1-4. Or use a generic IRGB if your software has one!


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Enabled       | HTP           | 8-bit        |
| 02            | Red           | HTP           | 8-bit        |
| 03            | Green         | HTP           | 8-bit        |
| 04            | Blue          | HTP           | 8-bit        |


# BlockChanger (WORKING IN 2.0.0)
Changes a block in the world. Uses `world.setBlockData` from `org.bukkit.World`, which actually changes the block on the server (as opposed to BlockUpdater which is cosmetic and only sends a fake block change packet). 


## Config

`EnabledState:String` - block which is resembling on-state.
`DisabledState:String` - block which is resembling off-state.
`Lit:boolean` - Whether block is lightable and shall be used as such (e. g. redstone_lamp)

## DMX Channel Assignments

Number of channels: 1

For the lazy: patch as a dimmer!


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Enabled       | HTP           | 8-bit        |


# BlockUpdater (WORKING IN 2.0.0)
Mimics updating a block in the world--this is purely cosmetic and does not send a real change to the server. 

## Config

`EnabledState:String` - block which is resembling on-state.
`DisabledState:String` - block which is resembling off-state.
`Lit:boolean` - Whether block is lightable and shall be used as such (e. g. redstone_lamp)

## DMX Channel Assignments

Number of channels: 1

For the lazy: patch as a dimmer!


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Enabled       | HTP           | 8-bit        |


# Command (UNTESTED IN 2.0.0)
Runs a command on the server. 

## Config

`Command:String` - the command to run. 

## DMX Channel Assignments

Number of channels: 1

For the lazy: patch as a dimmer!


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Enabled       | HTP           | 8-bit        |



# Crystal (WORKING IN 2.0.0)
Uses an end crystal to summon a beam. (Do not hit it in version 2.0.0 -- it will explode)

## Config

`MaxDistance:String` - maximum distance for the beam.

## DMX Channel Assignments

Number of channels: 5

For the lazy: I haven't seen a fixture that matches these assignments yet, sorry! 

Note: Use distance = 0 to essentially turn the fixture off. 


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Distance      | HTP           | 8-bit        |
| 02            | Pan           | LTP           | 16-bit hi    |
| 03            | Pan 2         | LTP           | 16-bit lo    |
| 04            | Tilt          | LTP           | 16-bit hi    |
| 05            | Tilt 2        | LTP           | 16-bit lo    |



# Firework (NOT WORKING IN 2.0.0)
Sets off a firework. When set to full it fires periodically. Otherwise just once.

## Config

`TickSize:int` - amount of system ticks in-between launches.

## DMX Channel Assignments

Number of channels: 2

For the lazy: I haven't seen a fixture that matches these assignments yet, sorry! Closest I have seen so far is maybe a generic smoke fixture with pump and fan channels, but with 2 channels it's probably worth the effort to just add your own custom light. 


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Enabled       | HTP           | 8-bit        |
| 02            | FireworkType  | LTP            | 8-bit       |



# FogMachine (NOT WORKING IN 2.0.0)
Pretty self explanatory: Sets off a firework. When set to full it fires periodically. Otherwise just once.

## Config

`TickSize:int` - amount of system ticks in-between particle spawns.
`MaxOffset:double` - max particle offset.
`MaxVelocity:double` - max particle velocity.
`Yaw:double` - directional yaw.
`Pitch:double` - directional pitch.

## DMX Channel Assignments

Number of channels: 4

For the lazy: I haven't seen a fixture that matches these assignments yet, sorry! 


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Velocity      | HTP           | 8-bit        |
| 02            | Particle      | LTP           | 8-bit        |
| 03            | Count         | LTP           | 8-bit        |
| 04            | Offset        | LTP           | 8-bit        |



# LogoDisplay (NOT WORKING IN 2.0.0)
Displays a logo or any soft of particle image. They can be set in respective config files.

## Config

`TickSize:int` - amount of system ticks in-between particle spawns.
`Size:double` - max size multiplicator.
`Yaw:double` - directional yaw.
`Pitch:double` - directional pitch.

## DMX Channel Assignments

Number of channels: 3

For the lazy: I haven't seen a fixture that matches these assignments yet, sorry! 


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Enabled      | HTP           | 8-bit        |
| 02            | Type         | LTP           | 8-bit        |
| 03            | Size         | LTP           | 8-bit        |



# MovingHead (WORKING IN 2.0.0)
Creates moving/rotating head for displaying a laser.

## Config

`MaxDistance:double` - maximum distance for a laser to go.
`TickSize:int` - amount of system ticks in-between colour change call.

## DMX Channel Assignments

Number of channels: 7

For the lazy: I haven't seen a fixture that matches these assignments yet, sorry! 


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Enabled      | HTP           | 8-bit        |
| 02            | Pan           | LTP           | 16-bit hi    |
| 03            | Pan 2         | LTP           | 16-bit lo    |
| 04            | Tilt          | LTP           | 16-bit hi    |
| 05            | Tilt 2        | LTP           | 16-bit lo    |
| 06            | Distance       | LTP          | 8-bit     |
| 07            | ColourChange   | LTP         | 8-bit    |




# ParticleFlare (WORKING IN 2.0.0)
Spawns particle at given location.

## Config

`TickSize:int` - amount of system ticks in-between particle spawns.
`MaxXOffset:double` - max. x offset.
`MaxYOffset:double` - max. y offset.
`MaxZOffset:double` - max. z offset.
`MaxTimt:double `- max. time.
`MaxSize:double` - max. size.

## DMX Channel Assignments

Number of channels: 8

For the lazy: I haven't seen a fixture that matches these assignments yet, sorry! AF-180 LED Fogger Co2 FX is kind of close but does not match completely and is 7 channels instead of 8. 


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Count         | HTP           | 8-bit        |
| 02            | Particle      | LTP           | 8-bit     |
| 03            | Offset        | LTP           | 8-bit     |
| 04            | Time          | LTP           | 8-bit     |
| 05            | Red           | LTP           | 8-bit    |
| 06            | Green         | LTP           | 8-bit     |
| 07            | Blue          | LTP           | 8-bit    |
| 08            | Size          | LTP           | 8-bit    |



# SongSelector (UNTESTED IN 2.0.0)
Selects and plays a song for all players to hear.

## Config

None

## DMX Channel Assignments

Number of channels: 1

For the lazy: patch as a dimmer!


| Channel       | Name          |  Type         | Size         |  
| ------------- | ------------- | ------------- | -------------|
| 01            | Selector         | HTP           | 8-bit        |

