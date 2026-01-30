**_Everything in here is for Console Mod 4.0+ Only_**

You will want to be using console mods project, if not you will need to manually add the nessasery actors/event/etc with the same names from console mods project or copy over some files from the console mod project and set them to never cook (This may cause errors as the project source will be different)

# Initial Setup

In your mods main actor (or whichever actor is relevant) implement the `BPI_ConsoleMod` interface.

To do this:
Go to `Class Settings`, under `Interfaces` click `Add` and search for `ConsoleMod` and add `BPI_ConsoleMod`. Then right click `OnConsoleModReady` and select `Implement Event`

Everything you want to do with console mod will happen after this event.

# Executing a command automatically via function

 1. Using the `ConsoleMod` pin from the `OnConsoleModReady` event, add the function `ExecuteCommand` and connect `PlayerExecutingCommand` to `GetLocallyControlledCharacter`.

To do this:
Drag the `ConsoleMod` pin from `OnConsoleModReady` and search for `ExecuteCommand`. Make sure both the execution pin and the target pin are connected. (ConsoleMod to Target and execution to execution)

Then right click on the node graph and search for `GetLocallyControlledCharacter` and connect the `ReturnValue` pin to `PlayerExecutingCommand`.

This should be the character of the person "executing" the command. If it's a server only command then it should only be run by the host, otherwise it will fail. You can connect the `PlayerExecutingCommand` pin any way you want as long as it is a DBDPlayer.

 2. Simply enter any valid console mod command (or UE or UETools command via the `ue` console mod command) in the `Command` field.

The `SilentExecution` pin simply prevents console mod from printing any output from the command. The `Remote` pin should never be ticked, it is just to tell console mod this command has been replicated and hasn't been executed by the host directly.

# Adding and using settings via console mod
This part is a bit more complicated than executing a command
 
 1. Using the `ConsoleMod` pin from the `OnConsoleModReady` event, add the function `AddSettingsCategory`

To do this:
Drag the `ConsoleMod` pin from `OnConsoleModReady` and search for `AddSettingsCategory`. Make sure both the execution pin and the target pin are connected. (ConsoleMod to Target and execution to execution)

 2. Connect `ObjectWithInterface` to `Self` (drag the pin and search for `Get a reference to self`) and set the `CategoryLabel` (this is seen by the player) and `ID` (Any text will work, I recommend you include your mods name)

 3. Create the settings data, one way to do this is to use the `MakeArray` node and then `Make SConsoleModSettings` for each item in the array. The `Value` entry for `SConsoleModSettings` is the default values of the setting, you'll want to set this data to something loaded from a save (If these settings are being saved)

The label pin is the name of the setting the player will see (keep it short), the ID is how you will check which setting was changed, make it unique and clear. The ToolTip text will appear when a player hovers their mouse over the setting, use this to describe the setting in more detail.

 4. Implement the event `OnSettingCahnged` under Interfaces (The same way you implmented `OnConsoleModReady`)

 5. Every time a setting is changed in your mods settings category, this event will fire. You can access the changed values via `Data` > `Break SConsoleModSettings` > `Value` and use the ID to see which setting has been changed.

From there you can use the data you recived however you like and you can also save it to a save file to be loaded next session (Saving and loading isn't handled by console mod, you'll need to implement that yourself)

# Adding a new command

 1. Create a child actor of `BP_ConsoleModCommand`, inside this actor is everything to do with executing your command. You'll do this for every command you want to add.

To do this:
In the place you want to create this actor (Eg Content/ModData/YourModsName) click Add/Import and select `BlueprintClass`, under `All Classes` search for `BP_ConsoleModCommand` and select it. Name the new actor something along the lines of `BP_ConsoleModCommand_TheNameOfYourCommand`

 2. Using the `ConsoleMod` pin from the `OnConsoleModReady` event, add the function `AddCommand`

 3.  Set the `ModName` (The name of your mod) and `CommandName` (This is what players will type to execute the command)

 4.  Create the command data, one way to do this is to create a `Make SConsoleModCommandData` node

- `CommandObjectClass` is the class of the command actor created in the first step.
- `ClientOnly` means that the command has no server only functionality and can be executed by clients without permission.
- `RequiresPermission` means that the command can only be executed by the host and any players with permission to execute server only commands
- `HideFromSearch` this prevents the command from appearing as a suggestion when player are typing in the command text box
- `Parameters` this is optional, it allows you to specify what parameters your command uses so they can appear in searches as the player types your command

In the parameters array, Index 0 is a parameter that can be placed anywhere in the command, Index 1 is right after the commands name eg `Fov [index 1]`, the rest of the indexes follow the same pattern, eg `Fov [Index 1] [Index 2] [Index 3]`. The parameter system is a bit complicated and can be skipped if you are confused/don't need it.