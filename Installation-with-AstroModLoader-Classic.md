# 📦 Install AstroModLoader Classic

Open the link: https://github.com/atenfyr/AstroModLoader-Classic

# 🧩 Install a .pak mod

Download the mod version in `.pak` file format. This is a `.zip` file with a `.pak` file inside.

Drag and drop the .zip file into the *AstroModLoader Classic* window.

Click Play. A warning message may appear if UE4SS is not installed. Accept the installation of UE4SS as it is required for the mods you have installed.

# 🖥️ Command-line pop-up window (optional)

Some mods may display a (black) command-line pop-up window. To avoid this, enable the console:

Open the `UE4SS-settings.ini` file.

In the file, search for and set `ConsoleEnabled` to `1`. Like that:

```ini
[Debug]
; Whether to enable the external UE4SS debug console.
ConsoleEnabled = 1
GuiConsoleEnabled = 0
GuiConsoleVisible = 0
```