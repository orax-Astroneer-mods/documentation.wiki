# ﻿Known issues

1. The game can crash on startup
This is probably an issue with UE4SS, I can't fix it. However, if the game crashes frequently on startup, try setting `bUseUObjectArrayCache` to false in the `UE4SS-settings.ini` file.

# ﻿Logging

If something isn't working as expected, your first step should always be to open the log file with a text editor (Notepad, Notepad++, etc.) to check for errors.
The logs are stored in the `UE4SS.log` file located in the ue4ss folder.

Alternatively, you can view logs in real-time via the UE4SS GUI Console.
To enable the GUI Console, edit `UE4SS-settings.ini` in the `[Debug]` section:
```ini
[Debug]
; Whether to enable the external UE4SS debug console.
ConsoleEnabled = 1
GuiConsoleEnabled = 1
GuiConsoleVisible = 1
```

# Links

- Astroneer Modding (Discord)  
The unofficial server for discussing, making, and sharing Astroneer mods!  
https://discord.gg/bBqdVYxu4k

- UE4SS (Discord)  
https://discord.gg/MFvUysppTS

- UE4SS Documentation  
https://docs.ue4ss.com/dev/