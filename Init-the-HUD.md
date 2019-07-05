To make a new HUD, you have to start with a initialization file. It is called `cl_init.lua` for our HUD system and it should be located in a folder with the name of your HUD inside the `hud` folder, shown in [`First Steps`](https://github.com/Alf21/TTT2/wiki/First-Steps).

Besides defining the base class with:

```lua
local base = "scalable_hud"
DEFINE_BASECLASS(base)
HUD.Base = base
```

In the next step, a function for the initialization has to be defined. It loos like this:

```lua
function HUD:Initialize()
    -- something
end
```

Inside of this element all HUD elements belonging to you custom scheme have to be forced. Keep in mind that you are not forced to implement all HUD elements found in TTT2. You can implement whichever you want, even adding new ones. But it is recommended to implement and force at least the main elements such as `tttinfopanel` and `tttwswitch` since they are always displayed. Some elements needed in the game, such as `tttdrowning`, `tttmstack`, `tttsidebar` etc will use a fallback when not implemented by you.

Additionaly elements like `tttminiscoreboard` found in `pure_skin` will **not** use a fallback when not implemented by you. If you want to use this feature without adding you own style to it, force the `pure_skin` ones. An example would look like this:

```lua
function HUD:Initialize()
    self:ForceElement("octagonal_playerinfo")
    self:ForceElement("octagonal_wswitch")
    self:ForceElement("octagonal_drowning")
    self:ForceElement("octagonal_mstack")
    self:ForceElement("octagonal_sidebar")
    self:ForceElement("octagonal_punchometer")
    self:ForceElement("octagonal_target")

    -- use pure skin fallback for roundinfo elements
    self:ForceElement("pure_skin_roundinfo")
    self:ForceElement("pure_skin_teamindicator")
    self:ForceElement("pure_skin_miniscoreboard")

    BaseClass.Initialize(self)
end
```

Fonts, default color and the path of the preview image are defined in this file as well.

You can check out an example [here](https://github.com/TTT-2/ttt2-octagonal-hud/blob/master/lua/terrortown/gamemode/shared/huds/octagonal/cl_init.lua).

---
[[Continue reading in the next chapter]](https://github.com/Alf21/TTT2/wiki/The-Base-Element)