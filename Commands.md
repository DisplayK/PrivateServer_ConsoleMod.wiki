All commands for Console Mod as of 4.0.0+

Commands are NOT case sensitive, As you type commands into the console window, commands matching what you are typing will appear.

You can enter min/max in place of a number to set the modifier to its maximum or minimum. 

For player parameters, you can enter `@0` to `@[anynumber]` for individual players or `@a` for all players and bots, `@s` for all survivors, `@k` for all killers and `@b` for all bots, `@sb` for all survivor bots, `@kb` for all killer bots and `@t` for the player you are looking at (best used when bound to a key)

You can also specify  `@[player, player, etc]` to use custom groups of players, eg `tp @[1, 3]` will teleport players 1 and 3, or you can also select players in the player list and use just `@` to use that selection, eg `tp @` will teleport any players selected in the player list

# IN-GAME
| Server/Client | Command | Parameters | Description |
| --- | --- | ---- | --- |
| Server | GiveItem | Allows you to give a player/players an item. |
| Server | healthstate | Change the specified players healthstate.Eg, `heathstate @s injured` will injure all survivors. |
| Server | Time | Change the speed the game runs at. Everything is affected. 1 is normal speed, 0 stops everything and 2 is 2x speed. |
| Server | fov | Change the field of view. Default survivor fov is 90 and killer is 87. |
| Client | HideHUD | Toggles the HUD on and off. |
| Server | Visible | Change players visibility. Wont fool bots. Eg: `VIsible false`, this will make you invisible. |
| Client | showlocation | Display your current location. |
| Client | Crosshair | Toggles a crosshair in the center of the screen |
| Server | tp | Teleport specified players to specified location/to you. Use `~` to specify your location |
| Server | auraall | Changes the visibility of serveral auras in centermeters. `aura 1600` will set the auras to be visible from 16 meters. |
| Client | ToggleHead | Changes the killers head position to the normal position and back to the firstperson position when run again, useful for thirperson killer/screenshots. |
| Client | Flightspeed | Change speed of flight mode. Default is 10. |
| Server | stop | Prevents the specified players from doing anything. |
| Server | unstop | Allows movement again after using the stop command |
| Server | Showownfootsteps | Will show survivors there stratchmarks. Requires a number, eg max. |
| Server | auraplayer | Shows the auras of all players, specify a number for range |
| Client | hitbox | Displays hitboxes, can't be turned back off |
| Server | godmode | Makes the player healthy at all times. Usage, Godmode @PLAYER Enable/Disable/Toggle, Eg Godmode @s Enable |
| Server | Kill | Sacrifice the specified players |
| Server | Spawn | Spawns the specified character from their name or role. Eg. `Spawn Dwight` or `Spawn Trapper`, Valid parameters are: `NoAI` this will spawn the character without AI, `Random` this will use a random spawn location |
| Client | showgameplaytags | Show all gameplay tags |
| Server | disablecollisions | Disable collisions for the specified players |
| Server | enablecollisions | Enable collisions for the specified players |
| Client | TpSeperation | Seperation distance when teleporting multiple players. Default is 30. |
| Client | getfov | Displays your current FOV |
| Client | checkhatch | Gets the hatches current state. |
| Client | offsetcamera | Set your cameras offset XYZ,  `OffsetCamera 0 100 0` |
| Server | Possess | Possess the specified character. `Possess @1` will make you possess the corresponding player. To make clients possess, `Possess @[player to make possess] @[player to be possessed]` |
| Server | GiveAI | Spawns an AI Controller and makes it possess the specified character |
| Server | ue | Run standard UE commands. |
| Server | SetScale | Values above 1 increase scale, values below (0.9 and down) decrease scale. 0.25 is quarter size. Takes player parameter. Setting 1 as the value will reset to normal size. (Correctly Syncs) |
| Server | SmallMode | Makes the specified players tiny and the camera should automatically update accordingly. |
| Client | bind | Bind a command to a key. Usage, `Bind `Command` `Key`` (You must use the quatation marks in the command), Example: `Bind `Spawn S random` `G``, this will spawn Survivors around the map when you press G |
| Client | unbind | Unbind the speicifed key, usage Unbind `KEY` or Unbind `All` (You must use the quatation marks in the command) |
| Server | gen | Allows you to damage, complete and prevent generatos from being completed in a specified range. Valid parameters are: `Damage`, `Reset`, `Complete`, `DisableRepair`, `EnableRepair` |
| Server | JumpMaxHoldTime | Sets the variable `JumpMaxHoldTime`, only useful if you have a jump mod. Default is 0.2 |
| Client | FixKeys | Updates keybindings for mods using the console mod keybinding system. Run this if you have an issue with keys not showing up in the settings tab. |
| Server | bot2v8 | Spawns bots to fill the match for 2v8, will spawn the correct ammount based on current player count |
| Client | ListCharacters | Print a list of all valid character names |
| Server | RemoveAllGameplayTags | Removes all gameplay tags from specified players |
| Server | Hook | Change the state of any hook, Usage `Hook Fix/Break Distance`. Eg `Hook Break max` this will break all hooks. |
| Client | RotateCamera | Allows you to change the Roll, pitch and yaw of the camera, Eg `RotateCamera 0 90 0` |
| Client | BoomArm | Allows boomarm variables to be changed (This relates to the camera) |
| Server | Respawn | Will respawn players if the current survivor count drops below the target. Eg `Respawn 8` will maintain 8 survivors in the match, if you dont specify a number it defaults to 4. Specifiy 0 to disable. |
| Server | GenCompletionNeeded | Allows you to change how many gens need to be completed. The number in the bottom right doesn't update instantly. |
| Server | TriggerEndGame | Instantly starts the end game collapse. |
| Server | SmallModeVaultDistance | Allows you to change the vault distance when in SmallMode. Valid parameters are `Window` or `Pallet` |
| Server | SpawnGen | Allows you to spawn a functional generator. Use command `GenCompletionNeeded` to change required gen count. |
| Server | ForeverMatch | Prevents generators from being repaired, respawns survivors and repairs all hooks every 30 seconds. Specify a number to set a respawn target or specify `disable` to turn off |
| Server | Destroy | Destroys the actor you are looking at. This is not limited to players. The game sometimes crashes when deleting things. |
| Server | WhatIsThis | Print out the ID for the actor/object you are looking at |
| Client | ResetHistory | Clears command history |
| Server | Blind | Blinds the spcified player for the specified duration, usage `Blind @a 5`, that will blind all players for 5 seconds |
| Server | ExitGates | Specify `Power` to power the exit gates or `Open` to open the exit gates (The end game collapes starts when the gates are opened) |
| Client | AspectRatio | Change the aspect ratio. Don't specify a number to see the current aspect ratio |
| Client | DisplayAttackZone | Shows the attack zone for the specified killer. Usage: `DisplayAttackZone @k` |
| Server | RemoveAI | Removes the controller from the specified players |
| Server | RemovePlayer | Removes the spcified player from the game |
| Server | AddPerk | Add perks to the spcified players using the perk id. Eg `AddPerk @s Sprint_Burst 1`, this will add level 1 Sprint Burst. It defaults to level 3 if no number is specified |
| Server | RemovePerks | Remove all perks from the specified players |
| Server | Allow | Allow specified players to execute server commands/use server only features |
| Server | RemoveItem | Removes items from the spcified player. Example Usage: `removeItem @s`, also works for removing killer powers |
| Server | Kick | Kicks a player from the game, use RemovePlayer for bots. |
| Client | ToggleStatusList | hides/unhides the default Player Status List |
| Server | AIAutoRestore | Disables/Enables auto restoring of AI when a character losses its AI for any reason. Specify Enable/Disable |
| Server | Tag | Set any of the games gameplay tags to a specified value for the specified player. |
| Client | Help | Opens the console mod wiki |
| Server | DisableEndGame | Prevent the end game collapse from starting, doesn't work if the end game has already begun |
| Client | HideFirstPersonFx | Hides things like undetectable smoke etc |
| Client | Alias | Allows adding a command that will execute another command with specific paramters set, eg: Alias Test `tag @s actionspeed 2 \| tag @s allmovementspeed 2`. Use `Alias remove [AliasName]` to remove alias |
| Server | Anim | Play animation on spceified characters. Eg `Anim [players (Optional)] [Animation ID/Random] [Loop True/False (Optional)]` or `Anim [players (Optional)] [Role/Auto] [Gender/Auto] [Animation ID/Random] [Loop True/False (Optional)] [Mesh Index (Optional)]` |
| Client | Export | Format and print data for console mod wiki |
| Server | Tpto | Teleport to another player |
| Server | Fill | Fill missing player slots with bots for 1v4. Specify numbers for custom player counts. Eg `Fill 4 16` will try to spawn 4 killers and 16 survivors, adjusted for players already in the match |
| Server | Sleep | Places a player into the dreamworld from freddy's power, works with or without freddy in the match |
| Server | Wake | Wakes a player from the dreamworld from freddy's power, works with or without freddy in the match |
| Server | StatusEffect | WIP Apply any status effect. Usage: `StatusEffect [effect_id] [duration] [custom_param]` |
# MAIN MENU
| Server/Client | Command | Parameters | Description |
| --- | --- | ---- | --- |
| Client | UE | Execute standard unreal engine/UETools commands |
| Client | ResetHistory | Clears command history |
| Client | Time | Change the speed the game runs at. Everything is affected. 1 is normal speed, 0 stops everything and 2 is 2x speed. |
| Client | Flightspeed | Change speed of flight mode. Default is 10. |
| Client | Fov | Change the field of view. Default survivor fov is 90 and killer is 87. |
| Client | TpSeperation | Seperation distance when teleporting multiple players. Default is 30. |
| Client | Help | Open the console mod wiki |
| Client | Alias | allows adding a command that will execute another command with specific paramters set, eg: Alias Test `tag @s actionspeed 2 \| tag @s allmovementspeed 2` |
| Client | Export | Format and print data for console mod wiki |
| Client | SkipLobby | Skip the lobby/connecting to players screen. Specify `Auto` to auto skip whenever you are on that screen |
| Client | spawndwight | spawn 1 dwight and then freeze survivor bots |
| Client | heal | Heal all survivors |
