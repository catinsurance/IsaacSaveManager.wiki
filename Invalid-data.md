Though the save manager has a built in data validator that will stop data from being saved if it would otherwise corrupt it, it is still important to know what to avoid to maintain good practices.

***

## Sparse Arrays

A sparse array is an array (an ordered table where all the keys are integers, starting from 1) with gaps in it. The json encoder will fill in the gaps with "null" until there are no gaps left, even if this requires inserting millions of values.

```lua
local normalArray = {"Apple", "Orange", "Banana", "Pear"}

local alsoNormalArray = {
    [1] = "Apple",
    [2] = "Orange",
    [3] = "Banana",
    [4] = "Pear"
}

-- This will create 997 "null" entries in your array when saved to file.
-- This can bloat file sizes, and is generally unexpected behavior!
local sparseArray = {
    [1] = "Apple",
    [2] = "Orange",
    [1000] = "Banana",
    [1001] = "Pear
}
```

## Invalid table key type

Tables can only have either strings or integers as keys. This means that the save manager does not allow functions, tables, decimals, or userdata (Isaac objects) as keys to values.

```lua
-- This won't work!
local badData = {
    [Vector(0, 1)] = "Apple"
}

-- No decimals!
-- Typically decimals are fine, but they convert all number keys to strings in the table.
-- This is unexpected behavior, and the save manager does not allow decimal keys as to avoid this.
local alsoBadData = {
    [0.1] = "Apple",
    [1.1] = "Orange",
}

-- You get the idea!
local superBadData = {
    [badData] = "Apple",
}
```

## Mixed table key types

Tables can only have either strings or integers as keys. Mixing the two would cause all integers to be converted to strings, which is unexpected as it's quite literally not what you saved. The save manager does not allow mixing key types as to avoid this.

```lua
-- There's string and integer keys here!
local badTable = {
    Apple = "Banana",
    [2] = "Orange"
}

-- Same as before, just a different way of doing it.
local alsoBadTable = {
    ["Apple"] = "Banana",
    [2] = "Orange"
}

-- No decimals!
-- Typically decimals are fine, but they convert all number keys to strings in the table.
-- This is unexpected behavior, and the save manager does not allow decimal keys as to avoid this.
local superBadTable = {
    [1] = "Apple",
    [1.1] = "Banana"
}
```

## Invalid numbers

Infinite numbers or NaN numbers are unable to be read by the json decoder, causing data to become broken. Therefore, the save manager does not allow these numbers.

```lua
local badTable = {
    Apple = 1/0 -- inf
    Banana = -1/0 -- -inf
    Orange = 0/0 -- NaN
}
```

## Improper value types

Tables containing anything other than strings, numbers, booleans, or other tables cannot be encoded by json.

```lua
local badTable = {
    Apple = 1,
    Banana = function()
        return 2
    end
}
```

## Circular references

Tables containing a reference to itself or a table higher up in its hierarchy cause stack overflows and therefore are not allowed by the save manager.

```lua
local badTable = {
    Apple = badTable
}
```