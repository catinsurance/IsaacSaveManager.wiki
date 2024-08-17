Trigger your own code during certain events inside the Save Manager.

###

## Adding callbacks

Adding callbacks within your mod is quite simple! It must be done after the manager is initialized. It works similarly to how you would add a normal callback for your mod.

### SaveManager.AddCallback(`string` callbackID, `function` callback)

- `callbackID` See available callback IDs below for available options.
- `callback` The function that the `callbackID` should call upon when it's triggered.

## Callback IDs

### SaveManager.Utility.PRE_DATA_LOAD - function(`table` modRef, `table` saveData, `boolean` isLuamod): saveData

Called before save data is loaded for the Save Manager, overwriting the previous data. Loading data is done as soon as the player is initialized when starting/continuing a run, upon using the luamod command, or if you have REPENTOGON, whenever a save file is selected.

- `modRef`: The ModReference this callback was added to, which is standard for all callbacks.
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`.
- `isLuamod`: Is true if the data was loaded through use of the `luamod` command. `false` otherwise.

You can return any table to overwrite the data before its loaded.

### SaveManager.Utility.POST_DATA_LOAD - function(`table` modRef, `table` saveData, `boolean` isLuamod)

Called after save data is loaded for the Save Manager, overwriting the previous data. Loading data is done as soon as the player is initialized when starting/continuing a run, upon using the luamod command, or if you have REPENTOGON, whenever a save file is selected.

- `modRef`: The ModReference this callback was added to, which is standard for all callbacks.
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`.
- `isLuamod`: Is true if the data was loaded through use of the `luamod` command. `false` otherwise.

### SaveManager.Utility.PRE_DATA_SAVE - function(`table` modRef, `table` saveData): boolean

Called before save data is saved for the Save Manager. Specifically done after copying the data for saving was done successfully, but before it's validated for json usage. Saving data is done when moving to a new floor, exiting/ending a run, or before the mod is unloaded (either through disabling the mod or using the `luamod` command).

- `modRef`: The ModReference this callback was added to, which is standard for all callbacks.
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`.

You can return any table to overwrite the data before its saved into the ModReference. This means it will not actually be available outside of POST_DATA_SAVE or until its loaded again.

### SaveManager.Utility.POST_DATA_SAVE - function(`table` modRef, `table` saveData)

Called after save data is saved for the Save Manager successfully. Saving data is done when moving to a new floor, exiting/ending a run, or before the mod is unloaded (either through disabling the mod or using the `luamod` command).

- `modRef`: The ModReference this callback was added to, which is standard for all callbacks.
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`.

## Example usage

```lua
local mod = RegisterMod("MyMod", 1)
local saveManager = require("src.saveManager")
saveManager.Init(mod)

function mod:OnPostDataLoad(dataCache, isLuamod)
    dataCache.file.other.HasLoaded = true
end

saveManager.AddCallback(SaveManager.Utility.CustomCallback.POST_DATA_LOAD, mod.OnPostDataLoad)

local function onPreDataSave(modRef, dataCache)
    dataCache.file.other.SaveThis = true
end

saveManager.AddCallback(SaveManager.Utility.CustomCallback.PRE_DATA_SAVE, onPreDataSave)
```