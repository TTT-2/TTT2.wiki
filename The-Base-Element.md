The base element of your hud should inherit from the TTT2 base hud element so you do not have to reimplement all the features such as rescaling, recoloring and repositioning. It is done like this:

```lua
local base = "dynamic_hud_element"
```

One important note is that the first part of this file name has to be the name of your hud!

Additionally this base class should be used for functions and variables that you use over and over again in your project. Since all following elements inherit from it, they are able to use this.

Check out the `octagonal_element.lua` from the octagonal HUD [here](https://github.com/TTT-2/ttt2-octagonal-hud/blob/master/lua/terrortown/gamemode/shared/hud_elements/base_elements/octagonal_element.lua). Feel free to copy the things needed for your HUD.

---
[[End of topic]]