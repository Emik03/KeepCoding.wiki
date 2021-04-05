`ModuleScript` also grants you access to a bunch of properties essential for module-creation.

#### `IsActive` (bool)

Returns whether lights are on. 
Auto-assigned into `OnActivate`.

#### `IsEditor` (bool)

Returns whether the module is ran in-game or the editor
Shorthand for `Application.isEditor`, which returns the same thing.

#### `IsSolved` (bool)

Returns whether the module has been solved.
It can only be assigned true by calling `Solve()`.

#### `IsStrike` (bool)

Returns whether the module has struck.
It can only be assigned true by calling `Strike()`
It can only be assigned false from `TPScript`'s `OnInteractSequence()`.

#### `IsNeedyActive` (bool)

Returns whether the needy is currently active.
Auto-assigned from events `OnNeedyActivation` (true) and `OnNeedyDeactivation` (false).

#### `ModuleId` (int)

Returns the current ID number of the module, which is the amount of times the module has been [instantiated](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html).

This makes each [instantiation's](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html) ID unique, making them differentiable in logging.

#### `TimeLeft` (int)

Returns the current number of seconds remaining on the timer.
`KMBombInfo` needs to be assigned for this property to work.

#### `ModBundleName` (string)

A public field which contains the entire mod's ID. Not to be mistaken with the module's ID, or ModuleType.
This is necessary to be able to obtain anything from the `PathManager` class.

#### `Version`

Returns the version number, obtained from finding and parsing modInfo.json, which is a file that comes with every mod.
Since this is meant to be used at runtime, calling this in the editor will simply return `Can't get Version Number in Editor`.

#### `TimeModeActive`, `TwitchPlaysActive`, `TwitchPlaysSkipTimeAllowed`, `TwitchShouldCancelCommand`, `ZenModeActive` (bool)

These values are set by the Twitch Plays mod using reflection.
For more information about them, refer to [this](https://github.com/samfundev/KtaneTwitchPlays/wiki/External-Mod-Module-Support#additional-implementation-tasks) repository.