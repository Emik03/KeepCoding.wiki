The first method that gets called on a MonoBehaviour is the `Awake()` method.
This means that in most cases, you want to use `Start()` as your initialization method.
In the event that you have to use `Awake()`, you have to specify the `new` keyword, as well as calling the `ModuleScript`'s `Awake()`.

```cs
private void Start()
{
}

private new void Awake()
{
    /*
        This calls the Awake method from the base script.
        Not calling it causes this script to ignore `ModuleScript`'s `Awake()`.
    */
    base.Awake();
}
```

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

The important thing about assign is that it will replace any given events.

```cs
// InteractHandler will only run once when Selectable.OnInteract is triggered.
Selectable.Assign(onInteract: InteractHandler);
Selectable.Assign(onInteract: InteractHandler);
```

You can also use lambda expressions to call functions that would otherwise require parameters, or write a method directly.

```cs
Selectable.Assign(onInteract: () => InteractHandler(false));

Selectable.Assign(onInteract: () => _myField = true);

Selectable.Assign(onInteract: () => {
    DoOneThing();
    DoAnotherThing();
});
```