### `ModInfo`
---

`ModInfo` is meant to store the data of the `modInfo.json` file located in every mod.

### Properties
---

#### `Id` (string)
Contains the ID of the mod, not to be mistaken with `ModuleScript.ModuleId`.

#### `Title` (string)
Contains the title of the mod.

#### `Author` (string)
Contains the author of the mod.

#### `Description` (string)
Contains the description of the mod.

#### `Version` (string)
Contains the current version of the mod.

#### `UnityVersion` (string)
Contains the current unity version of the mod.

### Methods
---

#### `Deserialize()`
Deserializes a json file, as specified by the path. 

This is used by the library to automatically obtain the version number, but can be used to read any `modInfo` file so long as you have the path.