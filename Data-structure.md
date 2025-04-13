Save data is structured in a specific, organized way.

***

## Data structure

The default save file looks like this when unedited:

```lua
{
    game = {
        run = {},
        floor = {},
        room = {},
        temp = {},
        pickupRoom = {},
        movingBox = {}
        treasureRoom = {},
        bossRoom = {},
    },
    gameNoBackup = {
        run = {},
        floor = {},
        room = {},
        temp = {}
    },
    file = {
        unlockApi = {},
        deadSeaScrolls = {},
        settings = {},
        other = {}
    }
}
```

The a save file is split up into three categories: `game`, `gameNoBackup`, and `file`. Let's go over each category.

### **`game`**
This holds data related to the current game. It has eight subcategories, each of which behave differently:

- `run`: Things in this table are persistent throughout the entire run.
- `floor`: Things in this table are persistent only for the current floor.
- `room`: Things in this table are persistent for the current floor and separates data by array of ListIndex.
- `temp`: Things in this table are persistent only for the current room.
- `pickupRoom`: Identical to the room save data, but meant specifically for pickups when outside of the room they're stored for.
- `movingBox`: Things in this table are persistent for the entire run, meant for storing pickups that are carried through Moving Box.
- `treasureRoom`: Things in this table are persistent for the entire run, meant for when you revisit Treasure Room in the Ascent.
- `bossRoom`: Things in this table are persistent for the entire run, meant for when you revisit Boss Room in the Ascent.

The `run`, `floor`, `room`, and `temp` saves are affected by [Glowing Hourglass](https://bindingofisaacrebirth.fandom.com/wiki/Glowing_Hourglass), an item which rewinds time by one room. A backup of all data here is kept for one room, and will be restored when this item is used.

### **`gameNoBackup`**

This category is identical to `game` with one key difference: it isn't affected by Glowing Hourglass. The vanilla game will rewind certain save data, such as the state of some passive items, when this item is used, but sometimes it is preferable to keep data consistent no matter what. The `pickupRoom`, `movingBox`, `treasureRoom`, and `bossRoom` saves are also not available here, as it is used exclusively to keep track of pickup data outside of their rooms and must stay accurate to what pickups exist in the run.

### **`file`**

All data in file is saved unconditionally, and will not be lost under any condition. Four categories can be found here:

- `deadSeaScrolls`: An arbitrary table that is intended to be used with [Dead Sea Scrolls](https://github.com/Meowlala/DeadSeaScrollsMenu), a library for creating custom menus.
- `minimapAPI`: An arbitrary table that is intended to be used with [MinimapAPI](https://github.com/TazTxUK/MinimapAPI), a library that reimplements, and as such grants a lot of control over, the minimap. SaveManager automatically handles overriding save data that MinimapAPI would normally do itself and, as such, is stored here.
- `settings`: An arbitrary table that is meant to be used to store settings for your mod.
- `other`: An arbitrary table that has no specific use. Good for storing anything you want specific to the save file that doesn't fit the other tables.

Anything can be stored these categories, and they're mainly there for organizational purposes.

***

The default structure of the save file is never to be edited, and doing so may cause issues with the mod.

***

## Data types
There are a total of six categories of data types that cover all of your data-saving needs. These aren't actual literal types you enter nor can see, just displayed for informational purposes.

- `Arbitray`: Not specific to any entity that is used for general purpose. Can be stored in any of the main four data subcategories. Accessed by not providing an entity when obtaining save data. The associated default data key is `SaveManager.DefaultSaveKeys.GLOBAL`.
- `Player`: Exclusive to players, unique to each player entity. Can be stored in any of the main four data categories. Accessed by providing an `EntityPlayer` object when retrieving save data. The associated default data key is `SaveManager.DefaultSaveKeys.PLAYER`.
- `Familiar`: Exclusive to familiars, unique to each familiar entity. It can be stored in any of the main four data categories. Accessed by providing an `EntityFamiliar` object when retrieving save data. The associated default data key is `SaveManager.DefaultSaveKeys.FAMILIAR`.
- `Slot`: Exclusive to slot machines, unique to each slot entity. Can only be stored in the `room` or `temp` data subcategories. Accessed by providing an `EntitySlot` object when retrieving save data. The associated default data key is `SaveManger.DefaultSaveKeys.SLOT`.
- `Pickup`: Exclusive to pickups, unique to each pickup entity. Can only be stored in the `room` or `temp` data subcategories. Accessed by providing an `EntityPickup` object when retrieving save data. The associated default data key is `SaveManager.DefaultSaveKeys.PICKUP`.
- `Bomb`: Exclusive to bombs, unique to each bomb entity. Can only be stored in the `room` or `temp` data subcategories. Accessed by providing an `EntityBomb` object when retrieving save data. The associated default data key is `SaveManager.DefaultSaveKeys.BOMB`.
- `Bomb`: Exclusive to NPCs with the `EntityFlag.FLAG_PERSISTENT` flag, unique to each NPC entity. Can only be stored in the `room` or `temp` data subcategories. Accessed by providing an `EntityNPC` object when retrieving save data. Does not have an associated default data key.
- `Grid`: Not specific to an entity that is separated by grid index per-room. Can only be stored in the `room` or `temp` data subcategories. Accessed by providing a Vector when retrieving save data, which is converted to a grid index. Does not have an associated default data key.