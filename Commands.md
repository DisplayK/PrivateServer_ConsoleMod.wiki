All commands for Console Mod as of 3.4.3

Commands are NOT case sensitive, As you type commands into the console window, commands matching what you are typing will appear. Feel free to copy and paste commands into the console window. 

You can enter max/min in place of a number to set the modifier to its maximum or minimum. 

For player parameters, you can enter `@0` to `@[anynumber]` for individual players or `@a` for all players and bots, `@s` for all survivors, `@k` for all killers and `@b` for all bots, `@sb` for all survivor bots, `@kb` for all killer bots and `@t` for the player you are looking at (best used when bound to a key)

| Server/Client | Command | Description |
| ------------- | ------------- | ------------- |
| Server | GiveItem | Allows you to give a player/players an item.|
| Server | Healthstate | Change the specified players healthstate.Eg, `heathstate @s injured` will injure all survivors |
| Server | timedilation | Change the speed the game runs at. Everything is affected. 1 is normal speed, 0 stops everything and 2 is 2x speed. |
| Client | FOV | Change your field of view. Default survivor fov is 90 and killer is 87 |
| Client | HideHUD | Toggles the HUD on and off |
| Server | Visible | Makes you invisivble if set to false. Wont fool the bots. Eg: "VIsible false", this will make you invisible. |
| Client | ShowLocation | Display your current location on screen |
| Client | crosshair | Toggles a crosshair in the center of the screen |
| Server | tp | Teleport specified players to specified location/to you. Use `~` to specifie your location, eg `tp ~ ~ 1000` will teleport you to Z 1000 without moving in another direction or `tp @s` to telelport players to you |
| Server | AuraAll | Changes the visibility of serveral auras in centermeters. `aura 1600` will set the auras to be visible from 16 meters |
| Client | FlightSpeed | Change speed of flight mode. Default is 10 |
| Server | Stop | Prevents the specified players from doing anything |
| Server | Unstop | Allows movement again after using the stop command |
| Server | Showownfootsteps | Will show survivors there stratchmarks. Requires a number for the range, eg max |
| Server | AuraPlayer | Shows the auras of all players, specify a number for range |
| Client | Hitbox | Displays hitboxes, can't be turned off |
| Server | Godmode | Makes the player healthy at all times. Usage, `Godmode @PLAYER Enable/Disable/Toggle`, Eg `Godmode @s Enable` |
| Server | Sacrifice | Sacrifice the specified players |
| Client | showchildrenmesh | Shows a list of all children of the Player Mesh |
| Client | showallsocketnames | Shows all bone names of the player |
| Server | GameplayTag | Set any of the games gameplay tags to a specified value for the specified player |
| Server | Spawn | Spawns the specified character from their name. Eg. `Spawn Dwight` or `Spawn Trapper` or `Spawn K` etc |
| Server | ShowGameplayTags | Show all gameplay tags |
| Server | DisableCollisions | Disable collisions for the specified players |
| Server | EnablecCollisions | Enable collisions for the specified players |
| Client | gameplaytagcount | Shows the number of gameplay tags |
| Client | tpseperation | Seperation distance when teleporting multiple players. Default is 30 |
| Client | showchildrenmat | Show all children of `Material Helper` |
| Client | GetFOV | Displays your current FOV |
| Client | CheckHatch | Gets the hatches current state |
| Client | showallactorspawners | Prints a list of all actor spawners |
| Client | OffsetCamera | Set your cameras offset X, Y, Z, Usage: `OffsetCamera 0 100 0` |
| Server | Possess | Possess the specified character. `Possess @1` will make you possess the corresponding player. To make clients possess, `Possess @[player to make possess] @[player to be possessed]` |
| Client | ShowAllComponents | Requires a player parameter. Show all components for the specified player. Don't specify a group of players |
| Server | ShowCompState | Show all components for the player state |
| Server | GiveAI | Spawns an AI Controller and makes it possess the specified character |
| --- | ue | Run standard UE commands. Also works for UETools commands |
| Server | SetScale | Values above 1 increase scale, values below (0.9 and down) decrease scale. 0.25 is quarter size. Takes player parameter. Setting 1 as the value will reset to normal size (Correctly Syncs with all players) |
| Server | SmallMode | Makes the player tiny and the camera should automatically update accordingly |
| Client | Bind | Bind a command to a key. Usage, `Bind "Command" "Key"` (You must use the quatation marks in the command), Usage `Bind "Spawn S random" "G"`, this will spawn Survivors around the map when you press G |
| Client | Unbind | Unbind the speicifed key, usage `Unbind "KEY"` or `Unbind "All"` (You must use the quatation marks in the command) |
| Server | Gen | Allows you to damage, complete and prevent generatos from being completed in a specified range. Valid parameters are: Damage, Reset, Complete, NoRepair. |
| Server | JumpMaxHoldTime | Sets the variable `JumpMaxHoldTime`, only useful if you have a jump mod. Default is 0.2. If clients execute this command they will simply desync |
| Client | FixKeys | Updates keybindings for mods using the console mod keybinding system. Run this if you have an issue with keys not showing up in the settings tab |
| Server | bot2v8 | Spawns bots to fill the match for 2v8, will spawn the correct ammount based on current player count |
| Client | ListCharacters | Print a list of all valid character names |
| Server | RemoveAllGameplayTags | Removes all gameplay tags from specified players |
| Server | Hook | Change the state of any hook, `Usage Hook Fix/Break Distance`. Eg `Hook Break max` this will break all hooks |
| Client | RotateCamera | Allows you to change the Roll, pitch and yaw of the camera, Eg `RotateCamera 0 90 0` |
| Client | BoomArm | Allows boomarm variables to be changed (This relates to the camera) |
| Server | Respawn | Will respawn players if the current survivor count drops below the target. Eg `Respawn 8` will maintain 8 survivors in the match, if you dont specify a number it defaults to 4. Specifiy 0 to disable |
| Server | GenCompletionNeeded | Allows you to change how many gens need to be completed. The number in the UI doesn't update instantly |
| Server | TriggerEndGame | Instantly starts the end game collapse |
| Server | SmallModeVaultDistance | Allows you to change the vault distance when in SmallMode. Valid parameters are Window or Pallet |
| Server | SpawnGen | Allows you to spawn a functional generator. Use command `GenCompletionNeeded` to change required gen repair count |
| Server | ForeverMatch | Prevents generators from being repaired, respawns survivors and repairs all hooks every 30 seconds. Specify a number to set a respawn target or specify "disable" to turn off |
| Server | DestroyTarget | Destroys the actor you are looking at. This is not limited to players. The game sometimes crashes when deleting things |
| Client | WhatIsThis | Print out the ID for the actor/object you are looking at |
| Client | ResetHistory | Clears command history, the command history is saved between sessions |
| Server | Blind | Blinds the spcified player for the specified duration, usage: `Blind @a 5` will blind all players for 5 seconds |
| Server | ToggleExitGatePower | Allows the exit gate switch to be used to open the gates. Client that execute this command will simply be desynced |
| Server | OpenExitGates | All exit gates open and the end game collapes starts |
| Client | AspectRatio | Change the aspect ratio. Don't specify a number to see the current aspect ratio |
| Client | AttackZone | Shows the attack zone for the specified killer. Usage: "AttackZone @1 true" or "AttackZone @1 false" |
| Server | RemoveAI | Removes the controller from the specified players |
| Server | RemovePlayer | Removes the spcified player from the game |
| Server | AddPerk | Add perks to the spcified players using the perk id. Eg `AddPerk @s Sprint_Burst 1`, this will add level 1 Sprint Burst. It defaults to level 3 if no number is specified |
| Server | RemovePerks | Remove all perks from the specified players |
| Server | Allow | Allow player to execute server commands |
| Server | RemoveItem | Removes items from the spcified player. Example Usage: `removeItem @s`, also works for removing killer powers |
| Server | Kick | Kicks a player from the game, use RemovePlayer for bots |
| Client | ToggleStatusList | hides/unhides the default Player Status List |