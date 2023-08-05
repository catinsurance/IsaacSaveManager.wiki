Creating data that is always present is easy.

###

## Editing the default save data

The default save data is a table exposed through `SaveManager.DEFAULT_SAVE`. You can either edit the data within your `main.lua` ***before initializing*** the save manager, or you can just edit the table directly in the save manager's lua file.

## Default player keys

Often times, it is desirable to save data pertaining specifically to a player. To store a table specific to a player, you can add `SaveManager.PLAYER_DEFAULT_SAVE_KEY` as a key to a value in any subcategory within `game` and `gameNoBackup`. An example:

```lua
SaveManager.DEFAULT_SAVE = {
    game = {
        run = {
            -- Now every player has this data assigned to them by default in the Glowing Hourglass effected run save.
            -- A player specific run save that is affected by Glowing Hourglass can be retrieved with "SaveManager.GetRunSave(entityPlayer)"
            [SaveManager.PLAYER_DEFAULT_SAVE_KEY] = {
                Test = "Hello, world!"
            }
        },
        floor = {
            [SaveManager.PLAYER_DEFAULT_SAVE_KEY] = {}
        },
        room = {
            [SaveManager.PLAYER_DEFAULT_SAVE_KEY] = {}
        }
    },
    gameNoBackup = {
        run = {
            [SaveManager.PLAYER_DEFAULT_SAVE_KEY] = {}
        },
        floor = {
            [SaveManager.PLAYER_DEFAULT_SAVE_KEY] = {}
        },
        room = {
            [SaveManager.PLAYER_DEFAULT_SAVE_KEY] = {}
        }
    },
    -- You cannot store default player data within "file"
    file = {
        unlockApi = {},
        deadSeaScrolls = {},
        settings = {},
        other = {}
    }
}
```

***

## Notes

A save table will have the default data patched into it before the game is saved and whenever data is restored because of Glowing Hourglass. This means that if default data is removed from the save table, that default data will be added back whenever a patch is made. Because of this, you should only add default data that is never expected to be removed from the save table.