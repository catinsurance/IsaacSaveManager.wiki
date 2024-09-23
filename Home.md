Welcome to the IsaacSaveManager wiki!

This wiki's pages is up to date for v2.1.3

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

* [Data structure](https://github.com/maya-bee/IsaacSaveManager/wiki/Data-structure)
* [Default data](https://github.com/maya-bee/IsaacSaveManager/wiki/Default-data)
* [Saving data](https://github.com/maya-bee/IsaacSaveManager/wiki/Saving-data)
* [Invalid data](https://github.com/maya-bee/IsaacSaveManager/wiki/Invalid-data)
* [Callbacks](https://github.com/catinsurance/IsaacSaveManager/wiki/Callbacks)
* [Inner Workings](https://github.com/catinsurance/IsaacSaveManager/wiki/Inner-Workings)