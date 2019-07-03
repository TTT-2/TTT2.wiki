In order to create a new HUD, you have to create a specific folder structure in your project.

```
YOUR_ADDON/
├── lua/
│   ├── autorun/
│   └── terrortown/
│       └── gamemode/
│           └── shared/
│               ├── hud_elements/
│               └── huds/
│                   └── YOUR_HUD_NAME/
├── materials/
│   └── vgui/
│       └── ttt/
│           └── huds/
│               └── YOUR_HUD_NAME/
└── resource/
    └── fonts/
```