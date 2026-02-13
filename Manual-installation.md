# ⚙️ UE4SS v3 experimental (requirement)

## 📥 Download the latest experimental version of UE4SS

Open [https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest)  
In the "Assets" section, download the ZIP that starts with "UE4SS_v3.0.1-".  
Extract the file.

### 🎮 Steam version

Unzip the UE4SS archive into `(GameInstallDir)\Astro\Binaries\Win64\`

[Example of an installation of UE4SS on the Steam version of the game:](https://www.google.com/search?q=https://tree.nathanfriend.com/%3Fs%3D(%2527optiQs!(%2527fancy!true~fullPath8~trail9gSlash8~rootDot8)~V(%2527V%25272Steam2steamapps2commQ2ASTRONEER2Z%2520AstroXB9ariesX%2520W964X3ue4ss*7jML_GenericFunctiQj7LoadkCheatManagerJCQsoleJKeyb9ds5L9eTrace75shared5SplitScreen7*IYHI.log0HI-sett9gs.9i03Astro-W964-Shipp9g.exe03dwmapiYCQfigXCQtentXPlug9s2%2527)~versiQ!%25271%2527)*XH0Z32%255C%255CH%25205*%25207Mod8!false9inH3%2520IUE4SSJEnablkQonVsource!X20Y.dll0Z%255Cnjs5BPker75%2501kjZYXVQJIH9875320*)
```
\Steam\steamapps\common\ASTRONEER\
└── Astro\
    ├── Binaries\
    │   └── Win64\
    │       ├── ue4ss\
    │       │   ├── Mods\
    │       │   │   ├── BPML_GenericFunctions\
    │       │   │   ├── BPModLoaderMod\
    │       │   │   ├── CheatManagerEnablerMod\
    │       │   │   ├── ConsoleEnablerMod\
    │       │   │   ├── Keybinds\
    │       │   │   ├── LineTraceMod\
    │       │   │   ├── shared\
    │       │   │   └── SplitScreenMod\
    │       │   ├── UE4SS.dll
    │       │   ├── UE4SS.log
    │       │   └── UE4SS-settings.ini
    │       ├── Astro-Win64-Shipping.exe
    │       └── dwmapi.dll
    ├── Config\
    ├── Content\
    └── Plugins\
```

## 🏢 Windows Store/Xbox Pass version

This specific guide for the Windows Store/Xbox version has not been verified. Some steps or folder paths may be incorrect. Use at your own risk.

Unzip the UE4SS archive into `(GameInstallDir)\Astro\Binaries\WinGDK\`

Example of an installation of UE4SS on the Windows Store/Xbox Pass version of the game:

```
├─ ASTRONEER\
│  ├─ Content\
│  │  ├─ Astro\
│  │  │  ├─ Binaries\
│  │  │  │  ├─ dwmapi.dll
│  │  │  │  ├─ ue4ss\
│  │  │  │  │  ├─ Mods\
│  │  │  │  │  │  ├─ BPML_GenericFunctions\
│  │  │  │  │  │  ├─ BPModLoaderMod\
│  │  │  │  │  │  ├─ CheatManagerEnablerMod\
│  │  │  │  │  │  ├─ ConsoleEnablerMod\
│  │  │  │  │  │  ├─ Keybinds\
│  │  │  │  │  │  ├─ LineTraceMod\
│  │  │  │  │  │  ├─ shared\
│  │  │  │  │  │  ├─ SplitScreenMod\
│  │  │  │  │  ├─ UE4SS.log
│  │  │  │  │  └─ UE4SS-settings.ini
```

## Set the engine version

To ensure the mod works correctly, you must manually update the engine version in the UE4SS settings.

1. Open the file `UE4SS-settings.ini` located in the `ue4ss` folder using a text editor (Notepad, Notepad++, etc.).

2. The file is located in the `ue4ss` folder.

3. Find the following section:
```ini
[EngineVersionOverride]
MajorVersion =
MinorVersion =
```

4. Modify it so it looks like this:
```ini
[EngineVersionOverride]
MajorVersion = 4
MinorVersion = 27
```

5. Save the file and restart the game.

## 🖥️ Command-line pop-up window (optional)

Some mods may display a (black) command-line pop-up window. This is the case with the TerrainTool mod. To avoid this, enable the console:

- Open the `UE4SS-settings.ini` file.

In the file, search for and set `ConsoleEnabled` to `1`. Like that:
```ini
[Debug]
; Whether to enable the external UE4SS debug console.
ConsoleEnabled = 1
GuiConsoleEnabled = 0
GuiConsoleVisible = 0
```

**More information:**  
- [https://docs.ue4ss.com/dev/installation-guide.html (Official Installation Guide)](https://docs.ue4ss.com/dev/installation-guide.html)  
- [UE4SS Discord Server Invite](https://discord.gg/7qhRGHF9Tt)

# 🧩 How to install a mod

Go to the "FILES" tab. Under "Main files", download the "normal" version.

**Note:** Do not download the PAK version if it exists. That version only contains a single `.pak` file specifically designed for "AstroModLoader Classic" and will not work for a manual installation.

**Example:**

<img width="1057" height="494" alt="example" src="https://github.com/user-attachments/assets/ca108d3e-5328-42b9-8c41-f3d785499251" />

## 🎮 Steam version

Unzip the mod archive into `(GameInstallDir)\Astro\Binaries\Win64\ue4ss\Mods\`

**How to find the game install directory in Steam?**  
Right click on the game > Manage > Browse local files.

You can copy `options.example.lua` (if exists) to `options.lua` otherwise it will be automatically copied on first run.

# 🔄 How to update a mod

If there is an `options.lua` file in the mod and if you already have an older version of the mod installed, delete your existing `options.lua` file or merge it with the new one.

