Creating data that is always present is easy.

***

## Editing the default save data

The default save data is a table exposed through `SaveManager.DEFAULT_SAVE` as well as three utility functions. You can either edit the data within your `main.lua` ***before initializing*** the save manager, or you can just edit the table directly in the save manager's lua file. It's recommended to take advantage of the utility functions for adding default data instead for the `game` and `gameNoBackup` saves, however, in order to make sure that default data is initialized properly.

## Default save keys

There are several different types of save keys to be able to add default data to specific entities or just arbitrary data. Below are the three functions used to store default data for runs and an example of using them.

### Default data utility functions

For using any of the default save keys, you will need to use `SaveManager.DefaultSaveKeys` followed by `.PLAYER`, `.FAMILIAR`, `.PICKUP`, `.SLOT`, `.BOMB`, or `.GLOBAL` or the direct string associated with them.

### SaveManager.Utility.AddDefaultRunData(`string` defaultSaveKey, `boolean` noHourglass = false)

This will create data that will always be present in a `run` save. *dataKey is not optional. noHourglass is.* 

- `defaultSaveKey`: Provide nothing/nil to add arbitrary data or the PLAYER/FAMILIAR default save key for data specific to those entities.
- `noHourglass`: If `true`, will instead add the data to the game save that is not affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.Utility.AddDefaultFloorData(`string` defaultSaveKey, `boolean` noHourglass = false)

This will create data that will always be present in a `floor` save. *dataKey is not optional. noHourglass is.* 

- `defaultSaveKey`: Provide nothing/nil to add arbitrary data or any of the default save keys for data specific to that key.
- `noHourglass`: If `true`, will instead add the data to the game save that is not affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.Utility.AddDefaultTempData(`string` defaultSaveKey, `boolean` noHourglass = false)

This will create data that will always be present in a `temp` save. *dataKey is not optional. noHourglass is.* 

- `defaultSaveKey`: Provide nothing/nil to add arbitrary data or any of the default save keys for data specific to that key.
- `noHourglass`: If `true`, will instead add the data to the game save that is not affected by the Glowing Hourglass' rewind mechanic.

There is an intentional lack of AddDefaultRoomData due to the discrepancy of where default data is stored and where it is actually located in a loaded save in this scenario, needing to be nested within another table with the room's ListIndex as a key. Saves must of course exist outside of a run, and default data cannot support having a ListIndex specified when this is the case.

### Adding default data for runs and for file-persistent data
```lua
local mod = RegisterMod("My Mod")
local saveManager = include("src.save_manager")

-- The available saves for file saves are "other", "settings", "unlockApi", and "deadSeaScrolls".
-- You can either edit it before initializing like so, or edit the SaveManager.DEFAULT_SAVE directly, but ONLY for file saves.
saveManager.DEFAULT_SAVE.file.other = {
    TestFile = "Hello world!"
}

-- Now every player has this data assigned to them by default in the Glowing Hourglass effected run save.
-- A player specific run save that is affected by Glowing Hourglass can be retrieved with "SaveManager.GetRunSave(entityPlayer)"
saveManager.Utility.AddDefaultRunData(SaveManager.DefaultSaveKeys.PLAYER, {TestPlayer = "Hello, world!"})

saveManager.Init(mod)
```

***

## Notes

A save table will have the default data patched into it before the game is saved and whenever data is restored because of Glowing Hourglass. This means that if default data is removed from the save table, that default data will be added back whenever a patch is made. Because of this, you should only add default data that is never expected to be removed from the save table.