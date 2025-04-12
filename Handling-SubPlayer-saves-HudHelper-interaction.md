This page is for the explicit purpose of detailing the "allowSoulSave" argument for all saves introduced in v2.2 and how to handle a specific interaction with HudHelper

***

# The Forgotten & The Soul

Unlike characters like J&E or Tainted Lazarus where they are distinct separate players, The Forgotten is the same character more or less, swapping between The Forgotten and The Soul, but with two separate health pools. The vanilla API provides EntityPlayer:GetSubPlayer(), which provides the second EntityPlayer responsible for holding the other form's health. The player is actually having their PlayerType swapped when changing forms, and their Collectible RNG seeds are consistent as a result. To allow for distinct save data between the two forms for health, `allowSoulSave` was introduced as an additional arg at the end of the Run, Floor, Room, and Temp save getters. If you are The Soul, and this argument is set to true, it will return a new save using the SubPlayer's Collectible RNG seed

# HudHelper

HudHelper v1.1.2 will pass the sub player EntityPlayer for the second row of hearts. However, the sub player itself has EntityPlayer:GetSubPlayer return nil and no other connection to the main form. When HudHelper passes the Forgotten as the main form and the Soul as the sub player, it will automatically use the appropriate saves, since The Soul is used for the SubPlayer save. When the other way around, however, with The Forgotten as the sub player, you will need to fetch the main player's save, as the SubPlayer Collectible RNG should only be meant for the Soul. HudHelper passes an additional argument `mainPlayer` for rendering health for the sub player, so you can do the following to fix this:

```Lua
--Will return the right save as the primary player
--As the SubPlayer, will return The Soul's save, since GetSubPlayer returns nil and the SubPlayer's RNG seed is what's used for The Soul
local player_run_save = Mod:RunSave(player, nil, true)

if mainPlayer and mainPlayer:GetPlayerType() == PlayerType.PLAYER_THESOUL then
    --As the SubPlayer, return the Forgotten's save instead
    player_run_save = Mod:RunSave(mainPlayer)
end
```