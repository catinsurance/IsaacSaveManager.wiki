Trigger your own code during certain events inside the Save Manager.

###

## Adding callbacks

Adding callbacks within your mod is quite simple! It must be done after the manager is initialized. It works similarly to how you would add a normal callback for your mod.

### SaveManager.AddCallback(`string` callbackID, `function` callback)

- `callbackID` See available callback IDs below for available options
- `callback` The function that the `callbackID` should call upon when it's triggered

## Callback IDs

### SaveManager.SaveCallbacks.PRE_DATA_LOAD - function(`ModReference` modRef, `SaveData` saveData, `boolean` isLuamod): saveData
Return Type: `SaveData`

Called after loading the data from the mod's save file but before loading it into the local save data. Modify the existing contents of the table or return a new table to overwrite the provided save data. `isLuamod` will return `true` if the mod's data was reloaded via the luamod command.

- `modRef`: The ModReference this callback was added to
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`
- `isLuamod`: Is true if the data was loaded through use of the `luamod` command. `false` otherwise

You can return any table to overwrite the data before its loaded

### SaveManager.SaveCallbacks.POST_DATA_LOAD - function(`ModReference` modRef, `SaveData` saveData, `boolean` isLuamod)

Called after loading the mod's save file and storing it in local save data.

- `modRef`: The ModReference this callback was added to
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`
- `isLuamod`: Is true if the data was loaded through use of the `luamod` command. `false` otherwise

### SaveManager.SaveCallbacks.PRE_DATA_SAVE - function(`ModReference` modRef, `SaveData` saveData): boolean
Return Type: `SaveData`

Called before validating the save data to store into the mod's save file. This will not run if there happens to be an issue with copying the contents of the save data or its hourglass backup. Modify the existing contents of the table or return a new table to overwrite the provided save data. As this is a copy, it will not affect the save data currently accessible.

- `modRef`: The ModReference this callback was added to
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`

### SaveManager.SaveCallbacks.POST_DATA_SAVE - function(`ModReference` modRef, `SaveData` saveData)

Called after storing save data into the mod's save file.

- `modRef`: The ModReference this callback was added to
- `saveData`: The entire save data with the table variables `game`, `gameNoBackup`, `hourglassBackup`, and `file`

## Example usage

```lua
local mod = RegisterMod("MyMod", 1)
local saveManager = require("src.saveManager")
saveManager.Init(mod)

function mod:OnPostDataLoad(saveData, isLuamod)
    saveData.file.other.HasLoaded = true
end

mod:AddCallback(saveManager.SaveCallbacks.POST_DATA_LOAD, mod.OnPostDataLoad)

local function onPreDataSave(modRef, saveData)
    saveData.file.other.SaveThis = true
end

mod:AddCallback(saveManager.SaveCallbacks.PRE_DATA_SAVE, onPreDataSave)
```

### SaveManager.SaveCallbacks.POST_ENTITY_DATA_LOAD - function(`ModReference` modRef, `Entity` entity)
Optional Arg: `EntityType`

Called after finishing initializing an entity. Does not necessarily mean if save data was created/loaded for the entity or not.

- `modRef`: The ModReference this callback was added to
- `entity`: Entity that was initialized. This will not actually be an Entity object, can pass one of the following: EntityPlayer, EntityFamiliar, EntityBomb, EntityPickup, EntityNPC

### SaveManager.SaveCallbacks.POST_GLOBAL_DATA_LOAD - function(`ModReference` modRef)

Called on POST_PLAYER_INIT for the first player, the earliest data can load, to load arbitrary data.

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.DUPE_PICKUP_DATA_LOAD - function(`ModReference` modRef, `EntityPickup` originalPickup, `EntityPickup` dupedPickup, `PickupSave` originalSave)
Optional Arg: `PickupVariant`
Return Type: `boolean`

Called when a pickup is initialized with the same InitSeed as an existing pickup in the room that has existing save data. Should not run twice for the same pickup. Return `true` to stop data from being copied.

- `modRef`: The ModReference this callback was added to
- `originalPickup`: The pickup that shares an InitSeed with the duped pickup
- `dupedPickup`: The newly initialized pickup that shared an InitSeed with an existing pickup in the room
- `originalSave`: The save data on the `originalPickup`. Will be a table with RerollSave and NoRerollSave

### SaveManager.SaveCallbacks.PRE_PICKUP_INITSEED_MORPH - function(`ModReference` modRef, `EntityPickup` pickup, `NoRerollSave` saveData)
Optional Arg: `PickupVariant`

Called when the pickup is detected to have an InitSeed change before save data is updated.

- `modRef`: The ModReference this callback was added to
- `pickup`: The pickup that was detected to have morphed with a new InitSeed

### SaveManager.SaveCallbacks.POST_PICKUP_INITSEED_MORPH - function(`ModReference` modRef, `EntityPickup` pickup, `NoRerollSave` saveData)
Optional Arg: `PickupVariant`

Called when the pickup is detected to have an InitSeed change after save data is updated.

- `modRef`: The ModReference this callback was added to
- `pickup`: The pickup that was detected to have morphed with a new InitSeed

### SaveManager.SaveCallbacks.PRE_ROOM_DATA_RESET - function(`ModReference` modRef)

Called before all list-indexed room data is reset when changing floors.

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.POST_ROOM_DATA_RESET - function(`ModReference` modRef)

Called after all list-indexed room data is reset when changing floors.

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.PRE_TEMP_DATA_RESET - function(`ModReference` modRef)

Called before all temporary room data is reset when changing rooms.

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.POST_TEMP_DATA_RESET - function(`ModReference` modRef)

Called after all temporary room data is reset when changing rooms.

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.PRE_FLOOR_DATA_RESET - function(`ModReference` modRef)

Called before all floor data is reset when changing floors.

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.POST_FLOOR_DATA_RESET - function(`ModReference` modRef)

Called after all floor data is reset when changing floors.

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.PRE_GLOWING_HOURGLASS_RESET - function(`ModReference` modRef)

Called when Glowing Hourglass is detected to have activated and is queued to reset all save data to the hourglass save

- `modRef`: The ModReference this callback was added to

### SaveManager.SaveCallbacks.POST_GLOWING_HOURGLASS_RESET - function(`ModReference` modRef)

Called after Glowing Hourglass reverts all save data has to the hourglass save

- `modRef`: The ModReference this callback was added to