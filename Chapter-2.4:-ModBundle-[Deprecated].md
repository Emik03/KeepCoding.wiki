## WARNING: This class no longer exists as of `KeepCoding` Version 3+.

### `ModBundle`
---

`ModBundle` is a simple component that stores information `KeepCoding` requires to properly function which automatically gets added when `ModuleScript` is used.

### Fields

#### `Name` (string)
---

The public field `Name` is a consequence of the fact that a mod's Id cannot be fetched at runtime. As a workaround, a value needs to be manually written.

To set this to the correct value, go to the dropdown `Keep Talking ModKit` located at the top of your Unity program. Go to `Configure Mod`.

A window to the right should reveal the `ModConfig`, a file that stores the module information. From there, refer to the top option `Id`.
- If this value is not set, set it to the name of your mod.

To get `KeepCoding` to function correctly, copy-paste the value of `Id` inside `Name` of the mod bundle component.
- If the field is otherwise empty or null, an error is thrown.