### `ModuleScript`
---

`ModuleScript` is the main script you will be working for, both for regular and needy modules. It has a ton of methods, properties, and other declarations to make module-creation easier.
### Properties
---

#### `IsActive` (bool)

Returns whether lights are on.

Auto-assigned into `OnActivate`.

#### `IsEditor` (bool)

Returns whether the module is ran in-game or the editor.

Shorthand for `Application.isEditor`, which returns the same thing.

#### `IsLastInstantiated` (bool)

Returns whether the module is the last instance that has been cloned by the game.

If an action is only meant to be done by one module on code that is run by all of them, this is the property to use.

**NOTE:** This property will not work correctly when called in `Awake()`, make sure to call it in `Start()` (frame 1) or later!

#### `IsSolved` (bool)

Returns whether the module has been solved.

It can only be assigned true by calling `Solve()`.

#### `HasStruck` (bool)

Returns whether the module has struck.

It can only be assigned true by calling `Strike()`

It can only be assigned false from `TPScript`'s `OnInteractSequence()`.

#### `IsNeedyActive` (bool)

Returns whether the needy is currently active.

Auto-assigned from events `OnNeedyActivation` (true) and `OnNeedyDeactivation` (false).

#### `IsVR` (bool)

Returns whether the game is being ran on Virtual Reality.

#### `Id` (int)

Returns the current ID number of the module, which is the amount of times the module has been [instantiated](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html).

This makes each [instantiation's](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html) ID unique, making them differentiable in logging.

#### `LastId` (int)

The last instantiation of the module.

#### `TimeLeft` (int)

Returns the current number of seconds remaining on the timer.

`KMBombInfo` needs to be assigned for this property to work.

#### `Version` (string)

Returns the version number, obtained from finding and parsing modInfo.json, which is a file that comes with every mod.

Since this is meant to be used at runtime, calling this in the editor will simply return `Can't get Version Number in Editor`.

#### `TP` (ITP)

Returns the interface of a component attached to the same game object as this one.

This is mainly meant to be used to access the properties that return fields which are reflected by Twitch Plays.

#### `Bomb` (KMBomb)

Returns the instance of the current bomb the module is on.

#### `Modules` (ModuleContainer[])

Contains every module on the bomb, encapsulated in `ModuleContainer`s.

#### `Sounds` (Sound[])

Contains every sound played by the module with `PlaySound()`.

You can easily mute the module by using the extension method to mute the property.

```cs
Sounds.StopSound();
```

### Methods
---

### [`Start()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Start.html) and [`Awake()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Awake.html)
---

The first method that gets called on a [MonoBehaviour](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.html) is the [`Awake()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Awake.html) method.
Because `ModuleScript` uses [`Awake()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Awake.html), it means that in most cases, you want to use [`Start()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Start.html) as your initialization method.
In the event that you have to use [`Awake()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Awake.html), you must specify the `new` keyword, as well as calling the `ModuleScript`'s [`Awake()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Awake.html).

```cs
private void Start()
{
}

private new void Awake()
{
    /*
        This calls the Awake method from the base script.
        Not calling it causes this script to ignore ModuleScript's Awake().
    */
    base.Awake();
}
```

### `OnActivate()`
---

`OnActivate()` is a method that is automatically assigned on the `OnActivate` event, meaning that you simply have to override the method for it to be called, without assigning it yourself.

```cs
public override void OnActivate()
{
    Debug.Log("This method runs when the lights turn on despite me not assigning it.");
}
```

### `OnModuleStrike()`

`OnModuleStrike()` is a method that will run whenever any module has struck. The Id of the module is passed in as an argument.

### `OnNeedySolved()`

`OnModuleStrike()` is a method that will run whenever any needy has been defused. The Id of the module is passed in as an argument.

### `OnSolvableSolved()`

`OnModuleStrike()` is a method that will run whenever any needy has been defused. The Id of the module is passed in as an argument.

### `OnTimerTick()`
---

`OnTimerTick()` is a method that will run whenever the total amount of seconds left on the timer change. For this method to work in the Editor you need  to add `KMBombInfo` as a [component](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html) on the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html) as your module script [component](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html), however in-game this is unnecessary as it pulls a `Bomb` [component](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html).

In order to get the amount of time left, you simply get the property `TimeLeft`.

```cs
public override void OnTimerTick()
{
    Debug.Log(TimeLeft);
}
```

### Methods
---

`ModuleScript` grants you access to a bunch of methods essential for module-creation.

### `ButtonEffect()`
---

`ButtonEffect()` is a basic button feedback method that assigns [transforms](https://docs.unity3d.com/ScriptReference/Transform.html) to the selectable automatically.

It also allows you to play multiple sounds at the same time on one line, both custom and game sounds.

```cs
ButtonEffect(Selectable, 1, "ButtonPress", KMSoundOverride.SoundEffect.ButtonPress);
```

### `Solve()`
---

Solves the module. Use this when the user has finished the module. You can pass in a string to log something.

```cs
Solve("Module solved!");
```

### `Strike()`
---

Strikes the module. Use this when the user makes a mistake. You can pass in a string to log something.

```cs
Strike("Strike because of X!");
```

### `Log<T>()`
---

Logs a message, you can specify what kind of logging you wish to have, or pass in multiple strings to log multiple individually.

```cs
var a = new int[] { 2, 2 };

Log(a, LogType.Error);
Log("Test", "1", "2", "3");
```

You can also use `Helper`'s `.Form()` extension method to pass in variables to the string. 

```cs
Log("The sequence is {0}, making the answer {1}.".Form(a, a.Sum());
```

`Form()` works for any string, not just inside `Log()`.

### `PlaySound()`
---

`PlaySound` allows you to play multiple game/custom sounds. It requires `KMAudio` to be on the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html).

The method accepts 1 of 2 data types, `string` will play a custom sound named after the string, and `KMSoundOverride.SoundEffect` will play an in-game sound effect.

```cs
PlaySound("CustomSound1", KMSoundOverride.SoundEffect.ButtonPress, "CustomSound2");
```

It will also return an [array](https://docs.microsoft.com/en-us/dotnet/api/system.array?view=net-5.0) of `Sound`, which is the instance for every sound played, and also includes `KMAudioRef`. This allows you to stop the sounds that have started playing.

```cs
var sounds = PlaySound("CustomSound1", "CustomSound2");
sounds.StopSound();
```

You can also specify sounds to loop.

```cs
PlaySound("CustomSound1", loop: true);
```

However, all sounds are required to be custom. An error is thrown if a default sound is used in a play sound call with looping enabled.

### `Dump()`
---

`Dump()` is the ultimate debugging tool which will log the variables inside. It attempts to deconstruct the item(s) provided automatically.

The log will always be a warning, and this is to remind the user to remove it after they're done, as well as the ability to include/exclude by clicking on the logging icons in [Unity](https://unity.com/).

Each variable must be a [lambda expression](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions) so that it is able to maintain the variable's name.

```cs
int[] a = new int[] { 2, 4, 5, 76, 102 };
var b = a.Shuffle(); // IEnumerable<int>

Dump(() => a, () => b);
```

You can also specify whether or not you wish to view the values of everything inside the [struct](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct)/[class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) by setting the first value to `true`.

```cs
var v = Vector3.zero;

Dump(true, () => v);
```

While on the subject of debugging, there is also another very useful method called `Call<T>()`.

In `Call<T>()` it simply runs an [action](https://docs.microsoft.com/en-us/dotnet/api/system.action-1?view=net-5.0) and returns itself afterward, this is very important because it means that you can log in the middle of a chain of extension methods without splitting them up. `Call<T>()` works excellently with `Dump`.

```cs
var words = Helper.GetValues<Spelling>()
    .SelectMany(s => Helper.GetValues<Casing>()
    .Select(c => s.ToTuple(c)))
    .ToArray()
    .ToDictionary(d => d.AssignCase());
```

Take this example for instance, let's say that you aren't sure if this gives you the right output, so let's intercept in the middle of it.

```cs
var words = Helper.GetValues<Spelling>()
    .SelectMany(s => Helper.GetValues<Casing>()
    .Call(o => Dump(() => o)) // This will not affect the output, however we are able to see what it currently is after SelectMany, but before Select.
    .Select(c => s.ToTuple(c)))
    .ToArray()
    .ToDictionary(d => d.AssignCase());
```

There is also an overload that allows you to default to log the argument.

```cs
var words = Helper.GetValues<Spelling>()
    .SelectMany(s => Helper.GetValues<Casing>()
    .Call() // This will not affect the output, however we are able to see what it currently is after SelectMany, but before Select.
    .Select(c => s.ToTuple(c)))
    .ToArray()
    .ToDictionary(d => d.AssignCase());
```

Using these tools can help save time finding out the values of specific variables.

### `Read<T>()` and `Write<T>()`
---

`Write<T>()` allows you to write data to `KeepCoding` that can be accessed by any other module that uses this assembly, while `Read<T>()` allows you to read from that stored data.

It requires that both mods use the same version of `KeepCoding` (as the assembly is strongly-named) so that the data can be interchanged and cross-compatible.

A key is used to identify the piece of data to write and read. Multiple different modules can use the same key because their moduleId is also used as part of this key.

Writing will not throw any exceptions, but reading does run the risk of throwing multiple exceptions for the following reasons:

1. The requested module doesn't exist.
2. The requested module does exist, but the key doesn't.
3. The requested key does exist, but it is in the wrong data type.

An example would be as follows...

```cs
// From assembly 'FirstModule.dll'
Write<int>("Example Key", 42);
```

```cs
// From assembly 'SecondModule.dll'
int[] test = Read<int>("ExampleModule", "Example Key");
Debug.Log(test.UnwrapToString()); // 42, assuming that write comes first.

// You can also suppress the exception for no key with 'allowDefault', but this will not suppress exceptions 1 and 3.
test = Read<int>("ExampleModule", "Example Key", allowDefault: true);
```