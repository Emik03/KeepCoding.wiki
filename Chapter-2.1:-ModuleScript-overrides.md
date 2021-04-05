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
        Not calling it causes this script to ignore `ModuleScript`'s `Awake()`.
    */
    base.Awake();
}
```

### `OnActivate()`
---

`OnActivate()` is a method that is automatically assigned on the `OnActivate` event, meaning that you simply have to override the method for it to be called, without assigning it yourself.

```cs
protected override void OnActivate()
{
    Debug.Log("This method runs when the lights turn on despite me not assigning it.");
}
```

Don't get intimidated by the special keywords! `protected` is simply the accessibility needed to go from `ModuleScript` to your module, while `override` means that you want to replace a method from `ModuleScript`.

### `OnTimerTick()`
---

`OnTimerTick()` is a method that will run whenever the total amount of seconds left on the timer change. If you do use this override remember to add `KMBombInfo` as a [component](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html) on the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html) as your module script [component](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html).

In order to get the amount of time left, you simply get the property `TimeLeft`.

```cs
protected override void OnTimerTick()
{
    Debug.Log(TimeLeft);
}
```