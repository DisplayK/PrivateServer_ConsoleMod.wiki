An explanation of how to use each command. WIP

Valid for 4.0.1+

# UE
*Client only, may have desync issues*

This allows you to execute Unreal Engine and UETools commands. The result of executing these commands are not garenteed, as the commands are not implemented by Console Mod and no feed back is provided.

`ue net.MaxPlayersOverride 8` this will execute the unreal engine command `net.MaxPlayersOverride` with a value of `8`

Whether or not the example ue command works is unrelated to Console Mod.

# **SERVER/PERMISSION ONLY COMMNDS**

# Gen
*Server Only / Permission Required*

Allows you to set the state of generators within a given range.

`Gen [player (optional)] [Damage/Reset/Complete/DisableRepair/EnableRepair] [range] [damage ammount for damage parameter]`

- Gen @2 Damage 1600 1`, this will damage all generators within `16` meters around player `2` by `100%`
- `Gen @2 Damage 1600 0.5`, this will damage all generators within `16` meters around player `2` by `50%`
- `Gen DisableRepair max`, this will prevent all generators from being completed, when generatots reach 90% they reset back to zero
- `Gen Damage 3200 1`, this will damage all generators within `32` meters of the player executing the command by `100%`

When no player is specified, the player executing the command is used for the center point of the range check.

## Parameters
| Parameter | Explanation |
| ------------- | ------------- | 
| Damage | Damages the generator, provide a range and damage ammount after this parameter |
| Reset | Resets the generator back to zero progress |
| Complete | Sets the generator to 100% complete |
| DisableRepair | Resets the generator when it reaches 90% |
| EnableRepair | Allows the generator to reach 100% |

# Hook
*Server Only / Permission Required*

Allows you to set the state of hooks within a given range.

`Hook [Fix/Break] [Range/All]`

- `Hook all` Will print the status of all hooks
- `Hook Fix All` This will fix all hooks
- `Hook Break 3200` This will break all hooks within 32 meters (3200) of the player executing the command
- `Hook @2 Break 3200` This will break all hooks around player 2 with a radius of 32 meters (3200)

#### Parameters
| Parameter | Explanation |
| ------------- | ------------- | 
| Fix | Fixes broken hooks |
| Break | Breaks non-broken hooks |

# Spawn
*Server Only / Permission Required*

Allows you to spawn characters, either randomly or with the characters name/role.

`Spawn [Character (Optional)] [Random (Optional)] [NoAI (Optional)] [Collision Handling Type (Optional)]`

- `Spawn` will spawn a random character
- `Spawn Random` will spawn a random character in a random location (based on hook positions)
- `Spawn s` will spawn a random survivor
- `Spawn Dwight` will spawn dwight
- `Spawn Dwight NoAI` will spawn dwight with no ai
- `Spawn Dwight IgnoreCollisions` will spawn dwight while ignoring collisions, thus allowing the character to be spawned inside walls etc
- `Spawn Dwight Random NoAI TryToAdjustDontSpawn` Will spawn dwight in a random location with no ai and the character will not spawn if a clear space is not found

The order of `Random`, `NoAI` and the collision handling type do not matter, only the character name is ordered, it must be first if specified.

### Parameters
| Parameter | Explanation |
| ------------- | ------------- | 
| Character Name | The name of the character to spawn, don't specify a name to spawn a random charatcer. Must be first parameter if specified at all |
| S | (Instead of a character name) A random Survivor will be used as the character
| K | (Instead of a character name) A random Killer will be used as the character
| Random | Random spawn points will be used (currently hooks are used to generate spawn locations) |
| NoAI | The character will not be given AI when spawned |
| Collision Handling Type | Specify how collisions should be handled (see below) |

### Collision Handling Types
| Name | Explanation |
| ------------- | ------------- | 
| IgnoreCollisions | Always Spawn, Ignore Collisions |
| TryToAdjust | Try to Adjust, But Always Spawn (ConsoleMod uses this by default) |
| TryToAdjustDontSpawn | Try to adjust, Don't Spawn If Still Colliding |
| DoNotSpawn | Do Not Spawn |
| Default | Default |

# Godmode
*Server Only / Permission Required*

Will make the specified players instantly heal when taking damage.

`Godmode [Player (Optional)] [Enable/Disable/Toggle]`

- `Godmode @s Enable` will enable godmode for all survivors
- `Godmode @s Toggle` will switch the current state of godmode for all survivors
- `Godmode @1 Disable` will disable godmode for player `1` (indexed from 0)

# Possess
*Server Only / Permission Required*

Possess the specified character or make another player possess a character.

`Possess [Character To Possess]` OR
`Possess [Current Character] [Character To Possess]`

- `Possess @2` This will make the player executing the command possess player `2` (indexed from 0)
- `Possess @1 @2` This will make player `1` possess player `2`, giving player `1` control over what was player `2`'s character

# SetScale
*Server Only / Permission Required*

Updates specified players scales. Syncs between all players and the camera automatically updates for the scale.

- `SetScale @a 0.25` This will make all players use the scale `0.25` 
- `SetScale @a 1` This will reset the scale of all players

# Healthstate
*Server Only / Permission Required*

Change the specified players healthstate. Can only be used on survivors.

`Healthstate [Player (Optional)] [Healthstate]`

`Healthstate @s healthy` will heal all injured players

### Healthstates
| State |
|---|
| Healthy |
| Injured |
| Dying |
| Dead |

# Kill
*Server Only / Permission Required*

Sacrifice the specified players. Can only be used on survivors.

`Kill [Player]`

- `Kill @s` will kill all survivors
- `Kill @k` will have no affect


# Visible
*Server Only / Permission Required*

Change players visibility. Wont fool bots.

`Visible [Player (Optional)] [True/False]`

`Visible @s false` will make all survivors invisible

# Teleport / tp
*Server Only / Permission Required*

Teleport specified players to specified location/to you. Use '~' to specify your location

`tp [Player (Optional)] [X] [Y] [Z]` OR
`tp [Player]`

- `tp @s` will teleport all survivors to the player executing the command
- `tp ~ ~ 1000` will teleport the player executing the command to Z 1000 without moving in another direction

# GameplayTag

*Server Only / Permission Required*

Add a gameplay tag to any player/players. Gameplay tags are used by perks, so you can add most perk effects with this command.

You can type `Tag` instead of `GameplayTag` to execute tthis command

`Tag [Player (Optional)] [Gameplay Tag] [Value]`

- `Tag ActionSpeed 10` will increase the player executing the commands action speed by `1000%`
- `Tag @s ActionSpeed 0.25` will increase all survivors action speed by `25%`
- `Tag @s ActionSpeed -0.5` will reduce all players action speed by `50%`
- `Tag @a ActionSpeed 0` will reset all players action speed

# Anim

*Server Only / Permission Required / Can be used by clients to play animations for their own character without permission*

Automation for the UE_TOOLS command `UETools_SoftConstructAnimSequence`. This console mod command is fully replicated (All players will see the animations) and uses console mods player selection system. Under the hood the command is contrusted like this: `UETools_SoftConstructAnimSequence CHARACTER_REFERENCE_NAME {SKELETAL_MESH_COMPONENT_INDEX} {ANIM_PATH}-- {ENABLE_LOOPING}`

Specifying Player/Role/Gender/Looping/Mesh Index is optional

`Anim [players (Optional)] [Role/Auto (Optional)] [Gender/Auto (Optional)] [Animation ID/Random] [Loop True/False (Optional)] [Mesh Index (Optional)]`

- `Anim [Animation ID/Random]` will play an animation on the player executing the commands character, this can also be done by clients without permission and it will still be replicated (All players in the match see the animation)
- `Anim @s [Animation ID/Random]` will player an animation on all survivors
- `Anim get m s` will print out all animations for male survivors


# **CLIENT ONLY COMMANDS** #

# Offset Camera
*Client Only*

Set your camera's XYZ offset.

`OffsetCamera [X] [Y] [Z]`

- `OffsetCamera 0 100 0` your camera will be adjusted by `100` on the `Y` axis
- `OffsetCamera 0 0 0` Thiss will reset your cameras offset

# BoomArm
*Client Only*

Allows boomarm variables to be changed (This relates to the camera)

`BoomArm [Pawncontrol/ProbeSize/TargetOffset/SocketOffset/ArmLength] [Number/True/False/XYZ]`

- `BoomArm Pawncontrol false` this will set `UsePawnControlRotation` to `false`
- `BoomArm ProbeSize 2` this will set `ProbeSize` to `2`
- `BoomArm TargetOffset 75 20 0` this will set `TargetOffset` to `75 20 0`
- `BoomArm SocketOffset 75 20 0` this will set `SocketOffset` to `75 20 0`
- `BoomArm ArmLength 2` this will set `ArmLength` to `2`

### Parameters
| Parameter | Explanation |
| ------------- | ------------- | 
| Pawncontrol | Selects the variable `UsePawnControlRotation`, specify `True` or `False` to enable/disable pawn control rotation |
| ProbeSize | Update the size of the camera's collisions, specify a number to change its value, dont specify a number to see its current value |
| TargetOffset | Update the offset from the target (Usally the player), Specify an XYZ to change the offset, specify nothing to see its current value |
| SocketOffset | Update the offset from the socket the camera is attched to, specify an XYZ to change the offset, specify nothing to see its current value |
| ArmLength |  specify a number to change the value, specify nothing to see its current value |

# Bind
*Client Only*

Bind a command to a key. All commands and all parameters can be used.

`Bind "[COMMAND]" "[KEY]"` (You must use the qutation marks)

`Bind "Spawn Dwight" "H"` This will spawn `Dwight` each time the `H` key is pressed

# Unbind
*Client Only*

Unbinds a bound command from the `Bind` command. Cannot be used to bind/unbind any other features, only commands.

`Unbind "[Key]"`

#  RotateCamera
*Client Only*

Allows you to change the Roll, pitch and yaw of the camera.

- `RotateCamera [Roll] [Pitch] [Yaw]`
- `RotateCamera 0 90 0` Updates the cameras `Pitch` Offset by `90` without changing the `Roll` or `Yaw`
