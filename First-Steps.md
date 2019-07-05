In order to create a new HUD, you have to create a specific folder structure in your project.

```
YOUR_ADDON/
├── lua/
│   ├── autorun/
│   │   └── ttt2_YOUR_HUD_NAME_force_download.lua
│   └── terrortown/
│       └── gamemode/
│           └── shared/
│               ├── hud_elements/
│               │   ├── base_elements/
│               │   │   └── YOUR_HUD_NAME_element.lua
│               │   ├── tttinfopanel/
│               │   │   └── YOUR_HUD_NAME_playerinfo.lua
│               │   └── bunch of others...
│               └── huds/
│                   └── YOUR_HUD_NAME/
│                       └── cl_init.lua
├── materials/
│   └── vgui/
│       └── ttt/
│           └── huds/
│               └── YOUR_HUD_NAME/
│                   └── preview.png
└── resource/
    └── fonts/
```

The `force_download` file in the `autorun` folder is not mendatory but recommended. You have to add the textures of your HUD, like the preview image found found in the `materials` folder, to a downloadlist at some place.

The file in `hud_elements/base_elements` is your base used by all of your following HUD elemenets. It is recommended to inherit from `dynamic_hud_element` to have all of the nice TTT2 features such as rescaling and repositioning. All your HUD elements will be placed in the same folder.

In order for your HUD to load at all, you have to create a `cl_init.lua` file in the right directory. It is the starting point of your custom HUD.

---
[[Continue reading in the next chapter]](https://github.com/Alf21/TTT2/wiki/Init-the-HUD)