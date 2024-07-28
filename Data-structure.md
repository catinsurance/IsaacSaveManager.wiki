Save data is structured in a specific, organized way.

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
- `pickup`: This data holds four further subcategories that is persistent for either the floor or the whole run, meant specifically for storing pickup data across rooms and floors.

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