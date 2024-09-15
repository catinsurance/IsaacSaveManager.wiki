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

There are many different functions for retrieving the different subcategories of data. **All of these functions will error if the save manager has not been initialized or the data has not been loaded from file before they were called.**

In regards to entities, this only supports players, familiars, pickups, slots, and grid entities. **Only players and familiars** can be accessed from the Run and Floor saves.

If your data is a pickup, it will return a table of the following:
- `InitSeed` - A stored InitSeed for internal tracking purposes.
- `RerollSave` - For save data. Will not reset when an item is rerolled or flipped.
- `NoRerollSave` - For save data. Will reset when an item is rerolled or flipped.
- `InitSeedBackup` - When an item is rerolled or flipped, a backup of `InitSeed` is stored here. Used to check if the next reroll or flip has this stored InitSeed.
- `NoRerollSaveBackup` - When an item is rerolled or flipped, a backup of `NoRerollSave` is stored here. Will restore `NoRerollSave` with itself instead of resetting it if the `InitSeedBackup` check goes through.

There is no punishment for storing data directly at the root of the table, however default data will only fill into RerollSave and NoRerollSave. It's advised you create a wrapper for accessing either save data points.

```lua
local mod = RegisterMod("My spectacular mod", 1)
local saveManager = include("scripts.save_manager")
saveManager.Init(mod)

function mod:GetPickupSave(pickup, rerollPersist)
    local pickupSave = saveManager.GetRoomFloorSave(pickup)
    return rerollPersist and pickupSave.RerollSave or pickupSave.NoRerollSave
end

function mod:OnPickupInit(pickup)
    local saveData = mod:GetPickupSave(pickup) --This save data will not persist when the pickup is rerolled or flipped
    local rerollSaveData = mod:GetPickupSave(pickup, true) --This save data will persist when the pickup is rerolled or flipped
    if not rerollSaveData.Foo then
        rerollSaveData.Foo = "Foo"
        saveData.Bar = "Bar"
    end
    print(saveData.Bar) --Will print once. After a reroll, this will print nil.
    print(rerollSaveData.Foo) --Will print every time the init function is triggered.
end
mod:AddCallback(ModCallbacks.MC_POST_PICKUP_INIT, mod.OnPickupInit)
```

Lastly, **DO NOT ACCESS SAVE DATA AT RUNTIME!! YOUR MOD WILL ERROR!!**
By runtime, this means right inside the lua file that's loaded when the mod is loaded, which is while the game is booting up. If you have arbitrary data you wish to use as early as possible, please use the `POST_DATA_LOAD` callback explained within the [Callbacks page](https://github.com/catinsurance/IsaacSaveManager/wiki/Callbacks)

## Data retrieval functions

### SaveManager.GetRunSave(entity `Entity?`, noHourglass `boolean = false`)

This will retrieve a `run` save. *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `noHourglass`: If `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.GetFloorSave(entity `Entity?`, noHourglass `boolean = false`)

This will retrieve a `floor` save. *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `noHourglass`: If `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.GetRoomFloorSave(entity `Entity?`, noHourglass `boolean = false`, listIndex `integer?`)
### SaveManager.GetRoomFloorSave(gridEnt `Vector?`, noHourglass `boolean = false`, listIndex `integer?`)

This will retrieve a `roomFloor` save. *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `gridEnt`: If a vector is provided instead of an entity, returns a grid index specific save.
- `noHourglass`: If `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.
- `listIndex`: If provided, returns save data for the provided `listIndex` instead of the index of the current room.

### SaveManager.GetRoomSave(entity `Entity?`, noHourglass `boolean = false`)

This will retrieve a `room` save. *All arguments are optional.* 

- `entity`: If an entity is provided, returns an entity specific save within the run save. Otherwise, returns arbitrary data in the save not attached to an entity.
- `noHourglass`: If `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.TryGetRun/Floor/RoomFloor/RoomSave()

Has all the exact arguments as their non-"Try" counterparts. This will **not** create new save data as opposed to the other functions when called. Useful if you wish to check if data exists without unnecessarily creating it.

### SaveManager.GetDeadSeaScrollsSave()

This will return the `deadSeaScrolls` save, which is intended to be used with [Dead Sea Scrolls](https://github.com/Meowlala/DeadSeaScrollsMenu).

### SaveManager.GetSettingsSave()

This will return the `settings` save, which is intended to be used to store configuration options for your mod.

### SaveManager.GetPersistentSave()

This will return the `other` save, which is intended to store anything.

### SaveManager.GetPickupSave()

This will return the unique `pickup` save, which returns a table of four data tables to hold pickup data for different scenarios once you move outside the room they were originally located in. **Data is removed from these tables** and re-added to the `game.roomFloor` save when re-entering the room the pickup is located in. **This is unnecessary for normal usage and mostly used internally. Please use the roomFloor save instead if you're just looking to get in-room pickup data.**

- `floor`: Pickup data will end up here in most cases. Data is persistent for the floor, removed when moving to a new floor.
- `treasureRoom`: Pickup data if it was located inside a treasure room, but will still be present in `floor`. Persistent for the entire run for the purpose of restoring data while in the Ascent sequence.
- `bossRoom`: Pickup data if it was located inside a boss room, but will still be present in `floor`. Persistent for the entire run for the purpose of restoring data while in the Ascent sequence.
- `movingBox`: Pickup data if it was stored inside Moving Box. Persistent for the entire run and is restored when using Moving Box again to unload it's contents.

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