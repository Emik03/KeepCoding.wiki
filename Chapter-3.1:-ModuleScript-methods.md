`ModuleScript` grants you access to a bunch of methods essential for module-creation.

### `ButtonEffect`
`ButtonEffect()` is a basic button feedback method that assignings transforms to the selectable automatically.
It also allows you to play multiple sounds at the same time on one line, both custom and game sounds.

```cs
ButtonEffect(Selectable, 1, "ButtonPress", KMSoundOverride.SoundEffect.ButtonPress);
```

### `Dump`
`Dump()` is the ultimate debugging tool which will log the variables inside. It attempts to deconstruct the data automatically.

The log will always be a warning, and this is to remind the user to remove it, as well as the ability to include/exclude by clicking on the logging icons in Unity.

Each variable must be a lambda expression so that it is able to maintain the variable's name.

```cs
int[] a = new int[] { 2, 4, 5, 76, 102 };
var b = a.Shuffle(); // IEnumerable<int>

Dump(() => a, () => b);
```

You can also specify whether or not you wish to view the values of everything inside the struct/class by setting the first value to `true`.

```cs
var v = Vector3.zero;

Dump(true, () => v);
```

Not specifying any lambda expressions will use reflection to capture every field and property on the current module.

```cs
Dump();
```

You can also make it output the values of each field/property using the same methodology as before.

```cs
Dump(true);
```

### `Solve`

Solves the module. Use this when the user has finished the module. You can pass in a string to log something.

```cs
Solve("Module solved!");
```

### `Strike`

Strikes the module. Use this when the user makes a mistake. You can pass in a string to log something.

```cs
Strike("Strike because of X!");
```

### `Log`

Logs a message, you can specify what kind of logging you wish to have, or pass in multiple strings to log multiple individually.

```cs
var a = new int[] { 2, 2 };

Log(a, LogType.Error);
Log("Test", "1", "2", "3");
```

You can also use .Form() to pass in variables.

```cs
Log("The sequence is {0}, making the answer {1}.".Form(a, a.Sum());
```

### `PlaySound`

`PlaySound` allows you to play multiple game/custom sounds. It requires `KMAudio` to be on the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html).

The method accepts 1 of 2 datatypes, `string` will play a custom sound named after the string, and `KMSoundOverride.SoundEffect` will play an in-game sound effect.

```cs
PlaySound("CustomSound1", KMSoundOverride.SoundEffect.ButtonPress, "CustomSound2", KMSoundOverride.SoundEffect.ButtonRelease);
```