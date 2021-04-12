### `PathManager`

`PathManager` handles everything related to managing paths and finding files.

None of the code within this class should be run on the editor, so please use the property `IsEditor` from ModuleScript or the global `Application.isEditor`.

### Getting the directory of a mod
---

To get the directory of a mod, simply type the Id of the mod you wish to grab.

To get itself, you can use the public field `ModBundleName`.

```cs
var selfModInfo = PathManager.GetPath(ModBundleName);
var otherModInfo = PathManager.GetPath("EmikModules");
```

This will throw an exception if the module cannot be found however.

To get the `ModInfo` of a mod, simply type the Id of the mod you wish to grab the `modInfo.json` from. 

```cs
var selfModInfo = PathManager.GetModInfo(ModBundleName);
var otherModInfo = PathManager.GetModInfo("EmikModules");
```

### Loading unmanaged libraries
---

Loading unmanaged libraries are easy thanks to the `PathManager.LoadLibrary()` method.

From `ModuleScript`, call the method. It is acceptable to call this on each [instantiation](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html) of a module, as there is a check to see if the same assembly is trying to load the same library name.
```cs
PathManager.LoadLibrary(ModBundleName, "libYourLibraryName");
```

You should add a [try-catch](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/try-catch) to make sure that the module doesn't freeze if it fails to run.
```cs
try
{
    PathManager.LoadLibrary(ModBundleName, "libYourLibraryName");
}
catch (FileNotFoundException e)
{
    Solve("The module failed to load the library, so therefore the only choice is to force a solve: {0}".Form(e.Message));
}
```

### File hierarchy
---

From there, you must follow a file structure inside of your mod:
- YourModName
    - dlls
        - x86
            - libYourLibraryName.dll
        - x86_64
            - libYourLibraryName.dll
        - libYourLibraryName.dylib
        - libYourLibraryName.so