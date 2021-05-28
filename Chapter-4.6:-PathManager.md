### `PathManager`

`PathManager` handles everything related to managing paths and finding files.

None of the code within this class should be run on the editor, so please use the property `IsEditor` from ModuleScript or the global `Application.isEditor`.

### Getting the name of an assembly.
---

You can pass in data from any assembly and return with the assembly's name. This is currently used to get the name of your assembly when you pass in generics or a type with any of the other methods.

```cs
string self = PathManager.NameOfAssembly(typeof(SelfType));
self = PathManager.NameOfAssembly(GetType());
self = PathManager.NameOfAssembly<SelfType>();
```

### Printing the hierarchy of a game object
---

You can take any game object and print its directory with the following:

```cs
PathManager.PrintHierarchy(gameObject);
```

If you want to see the entire hierarchy, you can use `PrintHierarchy` with no arguments, beware as this may lag the game.

```cs
PathManager.PrintHierarchy();
```

### Getting the directory of a mod
---

To get the directory of a mod, simply type the Id of the mod you wish to grab.

To get itself, you can pass in any element that is from your assembly, with `NameOfAssembly()`.

```cs
string selfPath = PathManager.GetPath("YourModId");
selfPath = PathManager.GetPath(GetType());
selfPath = PathManager.GetPath(typeof(SelfType));
selfPath = PathManager.GetPath<SelfType>();

string otherPath = PathManager.GetPath("AnotherModId");
```

This will throw an exception if the module cannot be found however.

To get the `ModInfo` of a mod, simply type the Id of the mod you wish to grab the `modInfo.json` from. 

```cs
var selfModInfo = PathManager.GetModInfo(GetType());
```

### Loading video clips
---

In order to get video clips to show up in the game, you first need to create a bundle file.

Simply assign your videos a tag, except instead of mod.bundle, it should be something else.

Then, go into the AssetBundler and be sure to include your bundle as a valid file alongside `mod.bundle`.

From there, you can call the method, this requires the name of your assembly, and the name of the bundle file.

```cs
PathManager.LoadVideoClips(GetType(), "myBundleName");
```

This returns an IEnumerator, the last of which will contain the video files.

A basic way of grabbing them could be along the lines of:

```cs
var clips = new VideoClip[0];

var enumerator = KeepCoding.PathManager.LoadVideoClips(GetType(), "hex");

while (enumerator.MoveNext())
{
    if (enumerator.Current.GetType() == typeof(VideoClip[]))
    {
        clips = (VideoClip[])enumerator.Current;
    }
}
```

Or alternatively...
```cs
var enumerator = KeepCoding.PathManager.LoadVideoClips(GetType(), "hex");

var obj = enumerator.AsEnumerable().Cast<object>().Last();

if (obj.GetType() == typeof(VideoClip[]))
    clips = (VideoClip[])clips;
```

Bare in mind that the game may lag since it won't be running the [`IEnumerator`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-5.0) asynchronously.

### Loading unmanaged libraries
---

Loading unmanaged libraries are easy thanks to the `PathManager.LoadLibrary()` method.

From `ModuleScript`, call the method. It is acceptable to call this on each [instantiation](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html) of a module, as there is a check to see if the same assembly is trying to load the same library name.
```cs
PathManager.LoadLibrary(GetType(), "libYourLibraryName");
```

You should add a [try-catch](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/try-catch) to make sure that the module doesn't freeze if it fails to run.
```cs
try
{
    PathManager.LoadLibrary(GetType(), "libYourLibraryName");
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