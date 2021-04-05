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