### `Start()` and `Awake()`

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

`ModuleScript` has 2 virtual methods that allow to be overriden, `OnActivate`, and `OnTimerTick`.

### `OnActivate()`
`OnActivate()` is a method that is automatically assigned on the `OnActivate` event, meaning that you simply have to override the method for it to be called, without assigning it yourself.

```cs
protected override void OnActivate()
{
    Debug.Log("This method runs when the lights turn on despite me not assigning it.");
}
```

Don't get intimidated by the special keywords! `protected` is simply the accessibility needed to go from `ModuleScript` to your module, while `override` means that you want to replace a method from `ModuleScript`.

Now we have established 2 ways to do the same thing, either assign the event with `Assign()` or use `OnActivate()`. In most situations overriding `OnActivate()` is clearer, however if you need to do something more dynamic, or you simply want to run one simple action, `Assign` is just as fine.

### `OnTimerTick()`

`OnTimerTick()` is a method that will run whenever the total amount of seconds left on the timer change. If you do use this override remember to add `KMBombInfo` as a component on the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html) as your module script component.

In order to get the amount of time left, you simply get the property `TimeLeft`.

```cs
protected override void OnTimerTick()
{
    Debug.Log(TimeLeft);
}
```