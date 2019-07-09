The TTT2 mark module is inspired by the classic GMOD [halo module](https://wiki.garrysmod.com/page/halo) but with greater performance and a nicer rendering. The usage is quite easy. All functions are called clientside.

![Mark Module Example Image](https://i.imgur.com/eo2TIO6.jpg)

## Adding Entities
Adding entities will render them until the map is reloaded. Therefore you have to handle the clearing by yourself, for example on the `PlayerSpawn` hook.

```lua
marks.Add(playerlist, color)
```

Be careful, the `playerlist` has to be a table. Therefore you have to pass the argument as `{ply}` if you only have one player to be highlighted.

## Removing Entities
Removing works the same way as adding entities but with this function.

```lua
marks.Remove(playerlist)
```

## Docs
Check out the documentation of all functions [in the code](https://github.com/TTT-2/TTT2/blob/50ef982b57757325700e4923c9816b839ad3c4f8/lua/includes/modules/marks.lua).

[[Check out this addon for an example]](https://github.com/TTT-2/ttt2-advanced_spectator/blob/master/lua/autorun/client/cl_spec_handler.lua)