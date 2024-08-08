Save data is structured in a specific, organized way.

***

## Data structure

The default save file looks like this when unedited:

```lua
{
    game = {
        run = {},
        floor = {},
        roomFloor = {},
        room = {},
        pickup = {
            floor = {},
            treasureRoom = {},
            bossRoom = {},
            movingBox = {}
        }
    },
    gameNoBackup = {
        run = {},
        floor = {},
        roomFloor = {},
        room = {}
    },
    file = {
        unlockApi = {},
        deadSeaScrolls = {},
        settings = {},
        other = {}
    }
}
```

As you can see, the a save file is split up into three categories: `game`, `gameNoBackup`, and `file`. Let's go over each category.

### **`game`**
This holds data related to the current game. It has five subcategories, each of which behave differently:

- `run`: This data is persistent for the whole run. This means that when the run ends, all data in this category is lost.
- `floor`: This data is persistent for the floor. This means that when the player enters a new floor, all data in this category is lost.
- `roomFloor`: This data is similar to `floor`, but separates data by each room's ListIndex, allowing for unique data per-room.
- `room`: This data is persistent for the room. This means that when the player enters a new room, all data in this category is lost.

This last subcategory is not considered part of the main four above.
- `pickup`: This data holds four further subcategories that is persistent for either the floor or the whole run, meant specifically for storing pickup data across rooms and floors. This is mostly used internally in the save manager and not meant for reading directly, but is accessible if you so choose.

All data in this category is affected by [Glowing Hourglass](https://bindingofisaacrebirth.fandom.com/wiki/Glowing_Hourglass), an item which rewinds time by one room. A backup of all data here is kept for one room, and will be restored when this item is used.

### **`gameNoBackup`**

This category is identical to `game` with one key difference: it isn't affected by Glowing Hourglass. The vanilla game will rewind certain save data, such as the state of some passive items, when this item is used, but sometimes it is preferable to keep data consistent no matter what. The `pickup` save data is also not available here, as it is used exclusively to keep track of pickup data outside of their rooms and must stay accurate to what pickups exist in the run.

### **`file`**

All data in file is saved unconditionally, and will not be lost under any condition. Four categories can be found here:

- `unlockApi`: An arbitrary table that is intended to be used with [UnlockAPI](https://github.com/dsju/unlockapi), a library for creating custom unlockables.
- `deadSeaScrolls`: An arbitrary table that is intended to be used with [Dead Sea Scrolls](https://github.com/Meowlala/DeadSeaScrollsMenu), a library for creating custom menus.
- `settings`: An arbitrary table that is meant to be used to store settings for your mod.
- `other`: An arbitrary table that has no intended use.

Anything can be stored within the following categories, and they're mainly there for organizational purposes.

***

The default structure of the save file is never to be edited, and doing so may cause issues with the mod.

***

## Data types
There are a total of six categories of data types that cover all of your data-saving needs. These aren't actual literal types you enter nor can see, just displayed for informational purposes.

- `Arbitray`: Not specific to any entity that is used for general purpose. Can be stored in any of the main four data subcategories. Accessed by not providing an entity when obtaining save data. The associated default data key is `SaveManager.DefaultSaveKeys.GLOBAL`.
- `Player`: Exclusive to players, unique to each player entity. Can be stored in any of the main four data categories. Accessed by providing an `EntityPlayer` object when retrieving save data. The associated default data key is `SaveManager.DefaultSaveKeys.PLAYER`.
- `Familiar`: Exclusive to familiars, unique to each familiar entity. It can be stored in any of the main four data categories. Accessed by providing an `EntityFamiliar` object when retrieving save data. The associated default data key is `SaveManager.DefaultSaveKeys.FAMILIAR`.
- `Slot`: Exclusive to slot machines, unique to each slot entity. Can only be stored in the `roomFloor` or `room` data subcategories. Accessed by providing an `EntitySlot` object when retrieving save data. The associated default data key is `SaveManger.DefaultSaveKeys.SLOT`.
- `Pickup`: Exclusive to pickups, unique to each pickup entity. Can only be stored in the `roomFloor` or `room` data subcategories. Accessed by providing an `EntityPickup` object when retrieving save data. The associated default data key is `SaveManager.DefaultSaveKeys.PICKUP`.
- `Grid`: Not specific to an entity that is separated by grid index per-room. Can only be stored in the `roomFloor` or `room` data subcategories. Accessed by providing a Vector when retrieving save data, which is converted to a grid index. Does not have an associated default data key.