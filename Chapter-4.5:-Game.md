### `Game`
---

`Game` contains information that can be only accessed through the game.

It contains nested classes for each part of the game it needs to access.

Anything inside this class should not be run on Unity as this makes it search for the game's dll, causing many errors.

### `ModSourceEnum` (nested enum)

Contains information about the way that a mod is stored. This is a replica of the game's `ModSourceEnum`, with the only difference being that its implementation lies in this library, making it accessible and safe to use in the editor.

### Constants
---

- Invalid (0)

This means that the mod is invalid.

- Local (1)

This means that the mod is stored locally. Within the game's application there can be a `/mods` folder.

- SteamWorkshop (2)

This means that the mod is stored from the workshop, which can be accessed from steam's workshop folder.

### `ModManager`
---

`ModManager` allows access into the game's mod path searching methods.

### Methods
---

#### `GetDisabledModPaths()`

Gets the disabled mod paths.

#### `GetAllModPathsFromSource()`

Gets all the mod paths that come from the region indicated by the provided `ModSourceEnum`.

#### `GetEnabledModPaths()`

Gets all the enabled mod paths that come from the region indicated by the provided `ModSourceEnum`.

### `PlayerSettings` (nested class)
---

`PlayerSettings` return the current player settings of the game.

### Properties
---

#### `InvertTiltControls` (bool)
Determines if vertical tilting is flipped or not.

#### `LockMouseToWindow` (bool)
Determines if the option to lock the mouse to the window is enabled.

#### `ShowLeaderboards` (bool)
Determines if the option to show the leaderboards from the pamphlet.

#### `ShowRotationUI` (bool)
Determines if the option to show the rotation of the User Interface is enabled.

#### `ShowScanline` (bool)
Determines if the option to show scanlines is enabled.

#### `SkipTitleScreen` (bool)
Determines if the option to skip the title screen is enabled.

#### `RumbleEnabled` (bool)
Determines if the VR or regular controllers vibrate.

#### `TouchpadInvert` (bool) 
Determines if the touchpad controls are inverted.

#### `UseModsAlways` (bool) 
Determines if the option to always use mods is enabled.

#### `UseParallelModLoading` (bool) 
Determines if the option to use parallel/simultaneous mod loading is enabled.

#### `VRModeRequested` (int)
Determines if VR mode is requested.

#### `AntiAliasing` (int)
The intensity of anti-aliasing currently on the game. Ranges 0 to 8.

#### `MusicVolume` (int)
The current music volume from the dossier menu. Ranges 0 to 100.

#### `SFXVolume ` (int)
The current sound effects volume from the dosssier menu. Ranges 0 to 100.

#### `VSync` (int)
Determines if VSync is on or off.

#### `LanguageCode` (string)
The current language code.