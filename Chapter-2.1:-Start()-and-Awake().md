The first method that gets called on a MonoBehaviour is the `Awake()` method.
Because `ModuleScript` uses `Awake()`, it means that in most cases, you want to use `Start()` as your initialization method.
In the event that you have to use `Awake()`, you must specify the `new` keyword, as well as calling the `ModuleScript`'s `Awake()`.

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