Details on how exactly the Save Manager functions with all of its systems.

***

## Pre-Initialization
The Save Manager typically stops you from using it before it's initialized. The only exception to this is adding default data through the use of the functions described in the [Default data](https://github.com/catinsurance/IsaacSaveManager/wiki/Default-data) page, which will prepare default data for when the manager is initialized. The reason why this is in place is to stop you from accessing data before it's gone through default data initialization, pickup data, and most important with REPENTOGON, before a save file is selected.

You can add default data for players, familiars, slots, or pickups. For Run and Floor data, you can only initialize players and familiars. Grid index-specific data and RoomFloor data cannot have default data added as it's unnecessary.

## Initialization
Initialization comes in two steps: Calling `SaveManager.Init()` to create the appropriate callbacks and having save data prepared for accessing. Attempting to access data before either of these happen will result in an error and any functions called to retrieve data will return nil.

## Important functions
The following are important functions to be knowledgeable of when this page refers to copying, patching, loading, or saving data

### SaveManager.Utility.DeepCopy(`table` tableToCppy)
Completely copies the provided table into a new table, which is the one returned. Used when saving data, or when transferring data to the hourglass backup

### SaveManager.Utility.PatchSaveFile(`table` deposit, `table` source)
Takes the `source` and has its contents inserted into the `deposit`, replacing the same data if it was already there, but not touching any other data.

### SaveManager.Load()
Patches a new table or the table of existing mod data into the current game data and the hourglass backup data. Runs the `PRE/POST_DATA_LOAD` custom callbacks. Will not run if the manager has not been initialized.

### SaveManager.Save()
Prepares a table by copying the current and hourglass backup save data and patching default data onto it. Runs the `PRE/POST_DATA_SAVE` custom callbacks. It goes through various checks to ensure that the copy and patch process is successful and that the data loaded is valdiated for JSON, as detailed in the page for [Invalid data](https://github.com/catinsurance/IsaacSaveManager/wiki/Invalid-data). If all of those checks have passed, data can be saved. The `PRE_SAVE_DATA` callback runs before the JSON validation check, `POST_SAVE_DATA` after data has been saved.

## Callbacks

Callbacks created are all Priority callbacks to allow the manager to save/load data appropriately as to not run in-between normal/mod-created priority callbacks.

### Hourglass Backup
- Priortity: EARLY
- Callbacks: MC_USE_ITEM
- For restoring hourglass data by copying backup hourglass data into the current game data. This stops data from being reset when travelling rooms.

### Data initialization
- Priority: IMPORTANT
- Callbacks: MC_POST_PLAYER_INIT, MC_FAMILIAR_INIT, MC_POST_PICKUP_INIT, and (REPENTOGON) MC_POST_SLOT_INIT, MC_POST_SAVESLOT_LOAD (No REPENTOGON) MC_POST_UPDATE
- The player init function actually runs twice: Once for arbitrary data, which loads any saved mod data, second for player data. Slot data is either initialized through `MC_POST_SLOT_INIT` with REPENTOGON or through `MC_POST_UPDATE` when the slot's `FrameCount <= 1`. Resets game data at the start of a run and initializes default data.

### Luamod
- Priority: EARLY
- Callbacks: MC_PRE_MOD_UNLOAD
- For saving the mod's data before it's unloaded, which is either when using the luamod command or when disabling the mod.
***
- Priority: IMPORTANT
- Callbacks: MC_INPUT_ACTION, (REPENTOGON) MC_MENU_INPUT_ACTION
- Runs at the absolute earliest as possible to reload data.

### Resetting, loading, and saving data
- Priority: EARLY
- Callbacks: MC_POST_NEW_ROOM, MC_POST_NEW_LEVEL, MC_POST_PICKUP_UPDATE, MC_USE_ITEM
- The NEW_ROOM and NEW_LEVEL callbacks reset data per room and floor as well as saving data per floor. The process involves making sure this code is not reset when loading into a run (as it runs after INIT functions), copying the appropriate save data into an hourglass backup and then patching the contents of the current save data with default data. `MC_POST_PICKUP_UPDATE` is for detecting when a pickup is rerolled to reset the "NoReroll" table of pickup save data and `MC_USE_ITEM` is used for ending the Moving Box check done in `MC_PRE_USE_ITEM`.
***
- Priority: LATE
- Callbacks: MC_PRE_GAME_EXIT, MC_POST_ENTITY_REMOVE, MC_PRE_USE_ITEM
- PRE_GAME_EXIT saves data before you exit the game if it is to create a continuable save. Will reset data game data otherwise. It has the unique trigger of also saving the data of pickups in the current room's index instead of the last room's index. `MC_POST_ENTTIY_REMOVE` will remove the data of players, familiars, slots, or pickups that are removed from the game. The exception to this is when exiting a run as the callback triggers it for every entity or if it's a pickup expected to be removed through Moving Box.

## Pickup data
Saving data for pickups is a very peculiar and interesting case. The following are all of the methods involved with storing data on pickups.

### Room exit/re-enter
Inside a room, per-pickup data is tracked through `GetPtrHash()` to keep track of the entity. When triggering `MC_POST_NEW_ROOM` or `MC_PRE_GAME_EXIT`, all pickups with data inside the `roomFloor` save that trigger `MC_POST_ENTITY_REMOVE` are stored inside a unique `pickup` table that's reset per-floor in the `game` save with a new identifier written as follows: `PICKUP_FLOORDATA_[Room's List Index]_[Pos X]_[Pos Y]_[InitSeed]`, replacing the brackets with the relevant content inside them. If the room you're exiting is a treasure or boss room, it saves into `pickupTreasureRoom` or `pickupBossRoom` respectively for the purpose of revisiting those rooms for the Ascent that is persistent for the whole run. When re-entering the room, the data is of course repopulated on `MC_POST_PICKUP_INIT` to the `roomFloor` save and tracks by `GetPtrHash()` again.

### Moving Box
When using Moving Box on `MC_PRE_USE_ITEM`, it turns a check to `true` so that any pickups removed in `MC_POST_ENTITY_REMOVE` are stored in the `movingBox` table under the game save instead of any other save. `MC_POST_USE_ITEM` turns this check back to `false`. Of course, using the item again, the check is also used on MC_POST_PICKUP_INIT to repopulate the data through the use of JUST their `InitSeed`.

### Myosotis
A trinket that takes pickups from the previous floor and brings them to the next. In this unique case, the pickups retain their `InitSeed`. Before resetting the floor data, if any player has Myosotis, it checks if any pickups in the pickup save match the init seed of newly spawned pickups through `MC_POST_PICKUP_INIT`. If so, it repopulates the `roomFloor` save with the new data.