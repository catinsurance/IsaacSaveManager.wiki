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

## Retrieving data

There are many different functions for retrieving the different subcategories of data. **All of these functions will error if the save manager has not been initialized or the data has not been loaded from file before they were called.**

### SaveManager.GetRunSave(player `EntityPlayer?`, noHourglass `boolean = false`)

This will retrieve a `run` save. *All arguments are optional.* 

- `player`: Providing a player returns a table within the run save specific to that player.
- `noHourglass`: If `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.GetFloorSave(player `EntityPlayer?`, noHourglass `boolean = false`)

This will retrieve a `floor` save. *All arguments are optional.* 

- `player`: Providing a player returns a table within the floor save specific to that player.
- `noHourglass`: If `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.GetRoomSave(player `EntityPlayer?`, noHourglass `boolean = false`)

This will retrieve a `room` save. *All arguments are optional.* 

- `player`: Providing a player returns a table within the roomsave specific to that player.
- `noHourglass`: If `true`, the returned table will not be affected by the Glowing Hourglass' rewind mechanic.

### SaveManager.GetUnlockAPISave()

This will return the `unlockApi` save, which is intended to be used with [UnlockAPI](https://github.com/dsju/unlockapi).

### SaveManager.GetDeadSeaScrollsSave()

This will return the `deadSeaScrolls` save, which is intended to be used with [Dead Sea Scrolls](https://github.com/Meowlala/DeadSeaScrollsMenu).

### SaveManager.GetSettingsSave()

This will return the `settings` save, which is intended to be used to store configuration options for your mod.

### SaveManager.GetPersistentSave()

This will return the `other` save, which is intended to store anything.

### SaveManager.GetPickupSave()

This will return the unique `pickup` save, which returns a table of four data tables to hold pickup data for different scenarios once you move outside the room they were originally located in. **Data is removed from these tables** and re-added to the `game.roomFloor` save when re-entering the room the pickup is located in.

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