[UnlockAPI](https://github.com/dsju/unlockapi) is a library that allows modders to create achievements and lock them behind bosses and challenges. It also allows the locking of a tainted character behind the closet.

While the save manager has a subcategory for UnlockAPI, you have to use the callback system to properly load and save data for it.

## Setting up the callbacks

The following example assumes you have already set up UnlockAPI.

```lua
-- mod is your ModReference
-- modName is the name you used in `RegisterMod()`
-- saveManager is the save manager
-- UnlockAPI is self-evident

function mod:PreSave(data)
    -- notice how this callback is provided the entire save file
    data.file.unlockApi = UnlockAPI.Library:GetSaveData(modName)
end

-- also notice that custom callbacks use a special function in the save manager!!!
saveManager.AddCallback(saveManager.Utility.CustomCallback.PRE_DATA_SAVE, mod.PreSave)

-- this primarily handles luamod
function mod:PostLoad(data)
    -- notice how this callback is provided the entire save file
    UnlockAPI.Library:LoadSaveData(data.file.unlockApi)
end

-- also notice that custom callbacks use a special function in the save manager!!!
saveManager.AddCallback(saveManager.Utility.CustomCallback.POST_DATA_LOAD, mod.PostLoad)

-- UnlockAPI wipes data on game start, which is later than the initial load, so load it again in that case.
function mod:PostLoadGameStart()
    local data = saveManager.GetUnlockAPISave()
    if data then
        UnlockAPI.Library:LoadSaveData(data)
    end
end

mod:AddCallback(ModCallbacks.MC_POST_GAME_STARTED, mod.PostLoadGameStart)
```

This completely handles the saving and loading of data for UnlockAPI.