Welcome to the IsaacSaveManager wiki!

***
## Setting up

Setting up the save manager is simple. A quick setup can be found below.

1. First, [download the latest release, found here.](https://github.com/maya-bee/IsaacSaveManager/releases)
2. Place the file anywhere in your mod. I recommend putting it in a neatly organized place, such as in a folder named "utility" that's within a greater "scripts" folder.
3. In your `main.lua` file, `include` the file.

```lua
local mod = RegisterMod("My spectacular mod", 1)
local saveManager = include("path.to.save.manager") -- the path to the save manager, with different directories/folders separated by dots
```

4. Initialize the save manager

```lua
saveManager.Init(mod)
```

***
## Tutorials

* Saving data
* Invalid data
* Default data
* Using with Dead Sea Scrolls
* Using with UnlockAPI