TTT2 supports perk and status symbols on the left side. To add these to your addon, you have to follow this tutorial.

# Perks

Adding perk symbols is really easy. An addon only needs one line added:
```lua
ITEM.hud = Material("vgui/ttt/perks/hud_nofiredmg.png")
```
[[See the full example here]](https://github.com/Alf21/ttt-item_nofiredmg/blob/master/lua/terrortown/entities/items/item_ttt_nofiredmg.lua)

# Status

A Status effect has to be registered clientside prior to using it. It can be done like this:
```lua
hook.Add("Initialize", "my_addon_ininit", function() 
    STATUS:RegisterStatus("unique_identifier", {
        hud = Material("vgui/ttt/PATH.png"),
        type = "bad", -- can be 'good', 'bad' or 'default'
        DrawInfo = function() return "Info" end, -- can be used to draw custom text on top of the status icon
        hud_color = Color() -- should not be used, is set automatically by type
    })
end)
```

From now on the status can be added client and serverside with the same functions. The first argument has to be the player (or a table of multiple players) when called on a server. These functions are available:

```lua
STATUS:AddStatus([ply,] id)
STATUS:AddTimedStatus([ply,] identifier, duration, showDuration)
STATUS:RemoveStatus([ply,] id)
```
`AddTimedStatus` has the cool feature that the icon is removed automatically after a short time period. Additionally it starts to flash five seconds prior to its removal. If you want the left duration to be shown on the icon, you can pass `true` as `showDuration` parameter. This will automatically pass the left time to the DrawInfo callback. However this can't be used together with the previously shown `DrawInfo` function.

[[Check out this example]](https://github.com/TTT-2/ttt2-role_pri/blob/master/lua/autorun/sh_priest_sidebar.lua)