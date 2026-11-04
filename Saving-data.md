Saving data with the save manager is automatic, so this article will go over how to edit the save data. [It is highly recommended to read this article first before reading this one.](https://github.com/maya-bee/IsaacSaveManager/wiki/Data-structure)

***

## Editing data

Editing data is as simple as retrieving it with the given function, then editing the table it returns. 
Below is an example mod that will increase two counters whenever you press F8: one counter is affected by the Glowing Hourglass's rewind mechanic, and another is not.

```lua
local mod = RegisterMod("My spectacular mod", 1)
local saveManager = include("scripts.save_manager") -- assuming "save_manager" is the save manager, and it's within a folder named "scripts"
saveManager.Init(mod)

function mod:OnRender()
    local player = Isaac.GetPlayer(0)
    if Input.IsButtonTriggered(Keyboard.KEY_F8, player.ControllerIndex) then
        local runDataWithoutBackup = saveManager.GetRunSave(nil, false) -- This is run-specific save data that is not affected by Glowing Hourglass
        local runData = saveManager.GetRunSave() -- This is run specific save data that *is* affected by Glowing Hourglass.
        if runData and runDataWithoutBackup then -- Check if they're both loaded!
            runData.foo = runData.foo and runData.foo + 1 or 1
            runDataWithoutBackup.bar = runDataWithoutBackup.bar and runDataWithoutBackup.bar + 1 or 1
        end
    end

    -- Try this with glowing hourglass!
    if Input.IsButtonTriggered(Keyboard.KEY_F9, player.ControllerIndex) then
        local runDataWithoutBackup = saveManager.GetRunSave(nil, false)
        local runData = saveManager.GetRunSave()
        if runData and runDataWithoutBackup then
            print("Foo in the run save: " .. runData.foo)
            print("Bar in the run save that ignores Glowing Hourglass: " .. runDataWithoutBackup.bar)
        end
    end
end

mod:AddCallback(ModCallbacks.MC_POST_RENDER, mod.OnRender)
```

You'll notice that `SaveManager.GetRunSave()` has two optional arguments. You can learn more about that below.

## Notes on retrieving data

1. There are many different functions for retrieving the different subcategories of data. **All of these functions will error if the save manager has not been initialized or the data has not been loaded from file before they were called.**
2. In regards to entities, this supports players, familiars, pickups, slots, grid indexes, bombs, and persistent NPCs. **Only players and familiars** can be provided into the Run and Floor saves.
3. If your data is a pickup, and attempt to use a generic save data getter, it will return a table of the following:
- `InitSeed` - A stored InitSeed for internal tracking purposes.
- `RerollSave` - For save data. Will not reset when an item is rerolled or flipped.
- `NoRerollSave` - For save data. Will reset when an item is rerolled or flipped.
- `InitSeedBackup` - When an item is rerolled or flipped, a backup of `InitSeed` is stored here. Used to check if the next reroll or flip has this stored InitSeed.
- `NoRerollSaveBackup` - When an item is rerolled or flipped, a backup of `NoRerollSave` is stored here. Will restore `NoRerollSave` with itself instead of resetting it if the `InitSeedBackup` check goes through.
4. There is no punishment for storing data directly at the root of the table, however default data will only fill into RerollSave and NoRerollSave. SaveManager provides unique functions to handle getting the right pickup save for you.

```lua
local mod = RegisterMod("My spectacular mod", 1)
local saveManager = include("scripts.save_manager")
saveManager.Init(mod, true, true)

function mod:OnPickupInit(pickup)
    local saveData = saveManager.GetNoRerollPickupSave(pickup) --This save data will not persist when the pickup is rerolled or flipped
    local rerollSaveData = saveManager.GetRerollPickupSave(pickup) --This save data will persist when the pickup is rerolled or flipped
    if not rerollSaveData.Foo then
        rerollSaveData.Foo = "Foo"
        saveData.Bar = "Bar"
    end
    print(saveData.Bar) --Will print once. After a reroll, this will print nil.
    print(rerollSaveData.Foo) --Will print every time the init function is triggered.
end
mod:AddCallback(ModCallbacks.MC_POST_PICKUP_INIT, mod.OnPickupInit)
```
5. The save manager, when resetting data of any kind, populates a new, empty table with the default data it's expected to have normally. As tables are "addresses" to the actual stored location in memory of your variables, if you try and save the table elsewhere like in a local variable, it is extremely likely to become out-of-sync with the save manager! Whenever you need your save data, ALWAYS stick to using the appropriate functions for fetching them, which is described later below.

6. Lastly, **DO NOT ACCESS SAVE DATA AT RUNTIME!! YOUR MOD WILL ERROR!!**
By runtime, this means right inside the lua file that's loaded when the mod is loaded, which is while the game is booting up. If you have arbitrary data you wish to use as early as possible, please use the `POST_DATA_LOAD` callback explained within the [Callbacks page](https://github.com/catinsurance/IsaacSaveManager/wiki/Callbacks).

## Data retrieval functions

### SaveManager.GetRunSave(entity `Entity?`, noHourglass `boolean = false`, allowSoulSave `boolean?`)

This will retrieve a `run` save. This is data that will last the entire run. *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `noHourglass`: If set to `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.
- `allowSoulSave`: If set to `true`, and if the passed entity is The Soul as the active form, will return a differently indexed save.

### SaveManager.GetFloorSave(entity `Entity?`, noHourglass `boolean = false`, allowSoulSave `boolean`)

This will retrieve a `floor` save. This data will last for the duration of the current floor. *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `noHourglass`: If set to `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.
- `allowSoulSave`: If set to `true`, and if the passed entity is The Soul as the active form, will return a differently indexed save.

### SaveManager.GetRoomSave(entity `Entity?`, noHourglass `boolean = false`, listIndex `integer?`, allowSoulSave `boolean?`)
### SaveManager.GetRoomSave(gridIndex `integer?`, noHourglass `boolean = false`, listIndex `integer?`, allowSoulSave `boolean?`)

This will retrieve a `room` save. This is a save that lasts for the duration of the current floor, but data is separated for every room in the floor. *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `gridIndex`: If an integer is provided instead of an entity, returns a grid index-specific save. This is primarily meant for grid entities, not to be confused with RoomDescriptor.GridIndex.
- `noHourglass`: If set to `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.
- `listIndex`: If provided, returns save data for the provided `listIndex` instead of the index of the current room.
- `allowSoulSave`: If set to `true`, and if the passed entity is The Soul as the active form, will return a differently indexed save.

### SaveManager.GetTempSave(entity `Entity?`, noHourglass `boolean = false`, allowSoulSave `boolean?`, allowSoulSave `boolean?)
### SaveManager.GetTempSave(gridIndex `integer?`, noHourglass `boolean = false`, listIndex `integer?`, allowSoulSave `boolean?`)

This will retrieve a `temp` save. This data will persist for the current room but will reset the moment the room is exited (not counting exiting & continuing the run). *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `gridIndex`: If an integer is provided instead of an entity, returns a grid index-specific save. This is primarily meant for grid entities, not to be confused with RoomDescriptor.GridIndex.
- `noHourglass`: If set to `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.
- `listIndex`: If provided, returns save data for the provided `listIndex` instead of the index of the current room.
- `allowSoulSave`: If set to `true`, and if the passed entity is The Soul as the active form, will return a differently indexed save.

### SaveManager.TryGet[Run/Floor/Room/Temp]Save()

Has all the exact arguments as their non-"Try" counterparts. This will **not** create new save data as opposed to the other functions when called. Useful if you wish to check if data exists without unnecessarily creating it.

### SaveManager.GetRerollPickupSave(pickup `EntityPickup`, noHourglass `boolean?`

A wrapper of `GetRoomSave` to provide convenient accessibility to the unique save data pickups provide. Provides a save for pickups that will persist between rerolls.

- `pickup`: The EntityPickup to obtain save data from.
- `noHourglass`: If set to `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.GetNoRerollPickupSave(pickup `EntityPickup`, noHourglass `boolean?`

A wrapper of `GetRoomSave` to provide convenient accessibility to the unique save data pickups provide. Provides a save for pickups that will not persist between rerolls.

- `pickup`: The EntityPickup to obtain save data from.
- `noHourglass`: If set to `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.TryGet[GetRerollPickup/GetNoRerollPickup]Save()

Has all the exact arguments as their non-"Try" counterparts. This will **not** create new save data as opposed to the other functions when called. Useful if you wish to check if data exists without unnecessarily creating it.

### SaveManager.GetDeadSeaScrollsSave()

This will return the `deadSeaScrolls` save; a file-specific save which is intended to be used with [Dead Sea Scrolls](https://github.com/Meowlala/DeadSeaScrollsMenu).

### SaveManager.MenuProvider

Not a function, but instead a table preloaded with all the MenuProvider functions you would normally need to provide for DSS.

### SaveManager.GetMinimapAPISave()

This will return the `minimapAPI` save; a file-specific save which is intended to be used with [MinimapAPI](https://github.com/TazTxUK/MinimapAPI). SaveManager automatically handles overriding save data that MinimapAPI would normally do itself and, as such, is stored here.

### SaveManager.GetSettingsSave()

This will return the `settings` save; a file-specific save which is intended to be used to store configuration options for your mod.

### SaveManager.GetPersistentSave()

This will return the `other` save; a file-specific save which is intended to store anything.

### SaveManager.GetOutOfRoomPickupSave()

This will return the unique `pickupRoom` save, which holds pickup data with a different, unique index than usual once you move outside the room they were originally located in. **Data is removed from these tables** and re-added to the `room` save when re-entering the room the pickup is located in. **This is unnecessary for normal usage and mostly used internally. Please use the `room` save instead if you're just looking to get in-room pickup data.**

## More examples

The multiple different room saves:
```lua
local mod = RegisterMod("Room save mod", 1)
local saveManager = include("save_manager")
local player = Isaac.GetPlayer()
saveManager.Init(mod)

function mod:OnNewRoom()
    -- This is a room save that is affected by Glowing Hourglass that does NOT pertain to any specific player.
    local room = SaveManager.GetRoomSave()

    -- This is a room save that is NOT affected by Glowing Hourglass that does NOT pertain to any specific player.
    local roomNoGHG = SaveManager.GetRoomSave(nil, true)

    -- This is a room save that is affected by Glowing Hourglass that is specific to a player.
    local roomPlayer = SaveManager.GetRoomSave(player)

    -- This is a room save that is NOT affected by Glowing Hourglass that is specific to a player.
    local roomPlayerNoGHG = SaveManager.GetRoomSave(player, true)
end

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, mod.OnNewRoom)
```