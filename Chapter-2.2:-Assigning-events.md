### `Assign()`

The most common action done in Start is to assign events to your fields.
The new way of assigning events is to call `Assign()` and add [Actions](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=net-5.0) for each argument.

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

The important thing about assign is that it will replace any given events.

```cs
// InteractHandler will only run once when Selectable.OnInteract is triggered.
Selectable.Assign(onInteract: InteractHandler);
Selectable.Assign(onInteract: InteractHandler);
```

You can also use lambda expressions to call functions that would otherwise require parameters, or write a method directly.

```cs
Selectable.Assign(onInteract: () => InteractHandler(false));

Selectable.Assign(onInteract: () => Debug.Log("Hello World!"));

Selectable.Assign(onInteract: () => {
    DoOneThing();
    DoAnotherThing();
});
```

Another important thing about `KMSelectable` assigning is that it has a special argument called `overrideBoolean`.

`OnCancel` and `OnInteract` are special in that these events return a value, unlike any other event. In *KeepCodingAndNobodyExplodes*, these parameters are still an `Action` meaning that you are unable to specify the return type directly.

When you return true in these events, the selectable will act as a module, where you can select it and it becomes the new highlighted/focused selectable, and a right click is required to go out of it. False on the other hand makes the selectable act as a button, where you simply press it.

By default it will ask whether or not the `KMSelectable` has children, if it does, the value returned will be `true`, and `false` otherwise.

`overrideBoolean` will replace this check in instances where you need it, for example if you have a module where the only selectable is the module itself, it would make the module act as a button. Setting it to true would fix this.

```cs
Selectable.Assign(onInteract: Debug.Log("This selectable will act as a module.", overrideBoolean: true);
OtherSelectable.Assign(onInteract: Debug.Log("This selectable will act as a button.", overrideBoolean: false);
```

`KMSelectable[]` use an `Action<int>`, meaning that an integer needs to be passed as an argument. The integer passed in is the index from the array that triggered the event.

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

`KMGameInfo` uses an `Action<bool>`, meaning that a boolean needs to be passed as an argument. The boolean passed in is whether the lights/alarm clock go on (true) and off (false).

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

`KMBombModule` and `KMNeedyModule` both use the native `Assign()` function from `ModuleScript`, this is because under `ModuleScript`, both regular and needy modules are treated the same. This is why there is only 1 `OnActivate` event, even though there are 2 different `OnActivate` events in the KMFramework.

```cs
Assign(onActivate: () => Debug.Log("The lights have turned on, and the timer is now ticking."));
```

### `Set<T>()`

Lastly, if you have any of your own delegates in need of assignment, you can use the extension method `Set<T>()`.
The reason to use this method as oppose to applying it directly is because it can cast the delegate to be compatible with the other delegate so long as they match signature, which means same parameter and return type.

```cs
public MyDelegate Delegate;

public delegate void MyDelegate();

private void Start()
{
    Action action = () => Debug.Log("This action matches signature with MyDelegate, so it is compatible.");

    action.Set(ref Delegate);
}
```

### `Cast<T>()`

You can also access the method that casts the delegate directly.

```cs
Action action = () => Debug.Log("This can turn into MyDelegate.");
MyDelegate myDelegate = Cast<MyDelegate>(action);
```