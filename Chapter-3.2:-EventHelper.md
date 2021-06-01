### `EventHelper`
---

`EventHelper` simplifies setting events and delegates, especially regarding the `KMFramework` data types.

### Methods
---

#### `StopSound()`
You can take an array of `KMAudioRef` and stop every element on the array without writing an iterator.

```cs
var sounds = new KMAudioRef[2];
sounds.StopSound();
```

#### `Assign()`

The most common action done in [`Start()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.Start.html) is to assign events to your fields.
The new way of assigning events is to call `Assign()` and add [actions](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=net-5.0) for each argument.

```cs
public KMSelectable Selectable;

private void Start()
{
    // Any KMFramework class with delegates now has an "Assign()" extension method, where the argument's name correspond to the events you want to assign.
    Selectable.Assign(onInteract: InteractHandler);
}

private void InteractHandler()
{
}
```
Assign is compatible with the following types: `KMSelectable`, `KMGameInfo`, `KMBombInfo`, and `KMSelectable[]`.

`KMBombModule` and `KMNeedyModule` are also compatible, but only from `ModuleScript`.

The important thing about `Assign()` is that it will replace any current events.

```cs
// InteractHandler will only run once when Selectable.OnInteract is triggered.
Selectable.Assign(onInteract: InteractHandler);
Selectable.Assign(onInteract: InteractHandler);
```

You can also use [lambda expressions](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions) to call methods that would otherwise require parameters, or even write a method directly.

```cs
Selectable.Assign(onInteract: () => InteractHandler(false));

Selectable.Assign(onInteract: () => Debug.Log("Hello World!"));

Selectable.Assign(onInteract: () => 
{
    DoOneThing();
    DoAnotherThing();
});
```

Another important thing about `KMSelectable` assigning is that the method has a special argument called `overrideReturn`.

`OnCancel` and `OnInteract` are special in that these events return a value, unlike any other event. In *KeepCodingAndNobodyExplodes*, these parameters are still an [`Action`](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=net-5.0) meaning that you are unable to specify the return type directly.

When you return true in these events, the selectable will act as a module, where you can select it and it becomes the new highlighted/focused selectable, and a right click is required to go out of it. False on the other hand makes the selectable act as a button, where you can press it and hold it, but it does not become the focus, and right clicking does nothing.

**WARNING:** When playing on VR, those that return true are actually filtered out, so be sure to have a VR-friendly mode in the form of a modsetting, or something else.

By default it will ask whether or not the `KMSelectable` has children, if it does, the value returned will be `true`, and `false` otherwise.

`overrideReturn` will replace this check in instances where you need it, for example if you have a module where the only selectable is the module itself, it would make the module act as a button. Setting it to true would fix this.

```cs
Selectable.Assign(overrideReturn: true, onInteract: Debug.Log("This selectable will act as a module.");
OtherSelectable.Assign(overrideReturn: true, onInteract: Debug.Log("This selectable will act as a button.", overrideReturn: false);
```

`KMSelectable[]` use an [`Action<int>`](https://docs.microsoft.com/en-us/dotnet/api/system.action-1?view=net-5.0), meaning that an integer needs to be passed as an argument. The integer passed in is the index from the array that triggered the event.

```cs
public KMSelectable[] Selectables;

private void Start()
{
    Selectables.Assign(onInteract: InteractHandler);

    Selectables.Assign(onInteract: i => Debug.Log(i));
}

private void InteractHandler(int i)
{
}
```

`KMSelectable[]` can also use a `Action<KMSelectable>` if needed.

```cs
private void Start()
{
    Selectables.Assign(onInteract: InteractHandler);
}

private void InteractHandler(KMSelectable selectable)
{
}
```

`KMGameInfo` uses an [`Action<bool>`](https://docs.microsoft.com/en-us/dotnet/api/system.action-1?view=net-5.0), meaning that a boolean needs to be passed as an argument. The boolean passed in is whether the lights/alarm clock go on (true) and off (false).

```cs
public KMGameInfo GameInfo;

private void Start()
{
    GameInfo.Assign(onAlarmClockChange: AlarmClockChangeHandler);

    GameInfo.Assign(onAlarmClockChange: b => Debug.Log(b));
}

private void AlarmClockChangeHandler(bool b)
{
}
```

`KMBombModule` and `KMNeedyModule` both use the native `Assign()` function from `ModuleScript`, this is because under `ModuleScript`, both regular and needy modules are treated the same. This is why there is only 1 `OnActivate` [action](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=net-5.0), even though there are 2 different `OnActivate` events in the KMFramework.

```cs
Assign(onActivate: () => Debug.Log("The lights have turned on, and the timer is now ticking."));
```

#### `Set<T>()`

If you have any of your own [delegates](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/) in need of assignment, you can use the extension method `Set<T>()` from `EventHelper`.
The reason to use this method as oppose to applying it directly is because it can cast the [delegate](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/) to be compatible with the other [delegate](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/) so long as they match signature, which means same parameter and return type.

```cs
public MyDelegate Delegate;

public delegate void MyDelegate();

private void Start()
{
    Action action = () => Debug.Log("This action matches signature with MyDelegate, so it is compatible.");

    action.Set(ref Delegate);
}
```

#### `Cast<T>()`

You can also access the method that casts the [delegate](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/) directly.

```cs
Action action = () => Debug.Log("This can turn into MyDelegate.");
MyDelegate myDelegate = Cast<MyDelegate>(action);
```

#### `CreateDelegate<T>()`

[Delegate.CreateDelegate](https://docs.microsoft.com/en-us/dotnet/api/system.delegate.createdelegate?view=net-5.0) can be used as an extension method, and automatically casted as a type.