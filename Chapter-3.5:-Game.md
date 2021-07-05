### `Game`
---

`Game` contains information that can be only accessed through the game.

It contains nested classes for each part of the game it needs to access.

This can be safely run in the Editor, as it will simply return default values as specified in the XML documentation.

### Properties
---

### `AddStrikes` (Action<GameObject, int>)

Gets a callable method that will add strikes to the bomb that comes from the caller.

Negative numbers are supported.

### `SetStrikes` (Action<GameObject, int>)

Gets a callable method that will set strikes to the bomb that comes from the caller.

### `Bomb` (object)

Gets the internal bomb component. 

Since a reference to the game isn't allowed under Unity it has to be boxed around object.

The true type is `Bomb`, part of `Assembly-CSharp.dll`.

### `Timer` (object)

Gets the internal timer component. 

Since a reference to the game isn't allowed under Unity it has to be boxed around object.

The true type is `TimerComponent`, part of `Assembly-CSharp.dll`.

### `Vanillas`

Gets all of the vanilla modules from the current bomb.

Since a reference to the game isn't allowed under Unity it has to be boxed around object.

The true type is `BombComponent`, part of `Assembly-CSharp.dll`.

### `ControlType` (nested enum)
---

Contains information about the way the game is being played. This is a replicate of the game's `Assets.Scripts.Input.ControlType`, with the only difference being that its implementation lies in this library, making it accessible and safe to use in the editor.

### Constants
---

- Gamepad (0)

This means that the game is being controlled with a gamepad controller.

- Gaze (1)

This means that the game is being controlled with a virtual reality headset.

- Mouse (2)

This means that the game is being controlled with a mouse.

- Motion (3)

This means that the game is being controlled with virtual reality headset and controller.

- Touch (4)

This means that the game is being controlled with touch controls.

- ThreeDOF (5)

This means that the game is being controlled with three degrees of freedom, part of virtual reality.

### `ModSourceEnum` (nested enum)
---

Contains information about the way that a mod is stored. This is a replica of the game's `Assets.Scripts.Mods.ModInfo.ModSourceEnum`, with the only difference being that its implementation lies in this library, making it accessible and safe to use in the editor.

### Constants
---

- Invalid (0)

This means that the mod is invalid.

- Local (1)

This means that the mod is stored locally. Within the game's application there can be a `/mods` folder.

- SteamWorkshop (2)

This means that the mod is stored from the workshop, which can be accessed from steam's workshop folder.

### `KTInputManager` (nested class)
---

`KTInputManager` allows access into how the game is being interacted with.

### Properties
---

#### `IsCurrentControlTypeVR` (bool)

Determines if the current way the game is being controlled is VR-related.

It uses `CurrentControlType` to check if it's any of `ControlType.Gaze`, `ControlType.Motion`, or `ControlType.ThreeDOF`.

#### `CurrentControlType` (ControlType)

Gets the current controller type of the game.

### `MasterAudio` (nested class)

`MasterAudio` allows access into the master channel that the game uses to play sounds.

### Properties

#### `IsGroupInfo` (Func<string, bool>)
Determines whether a given string has a group info.

#### `GroupInfo` (Func<string, object>)
Gets the group info of a given string.

Since a reference to the game isn't allowed under Unity it has to be boxed around object.

The true type is `AudioGroupInfo`, part of `Assembly-CSharp.dll`.

### `Mission` (nested class)
---

`Mission` allows access into the game's mission state.

### Properties
---

#### `IsPacingEvents` (bool)

Determines whether or not all pacing events are enabled.

#### `Description` (string)

The description as it appears in the bomb binder.

#### `DisplayName` (string)

The mission name as it appears in the bomb binder.

#### `ID` (string)

The ID of the mission.

### `ModManager` (nested class)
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