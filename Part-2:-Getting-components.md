To demonstrate the essentials, let us recreate the modded module [egg](https://ktane.timwi.de/HTML/egg.html) by Red Penguin and Danny7007 with some additional production value.

If we simplify the rules of the module, we have:

> "Press the egg when the last digit of the timer is equal to the last digit of the serial number."

The first thing to understand is getting a component.

There are normally 2 main methods in doing so.

```cs
// Method 1: Assign this from Unity.
[SerializeField]
private KMBombModule _module1;

// Method 2: Use GetComponent<KMBombModule> and cache the result.
private KMBombModule _module2;

private void Start()
{
    _egg2 = GetComponent<KMBombModule>();
}
```

`KeepCoding` offers a better solution for Method 2, which doesn't require declaring a field, and uses a method from `CacheableBehaviour`.

```cs
Get<KMBombModule>();
```

Wouldn't calling this repeatedly be inefficient? Not in this case, as the method **stores the result after its been called for the first time**.

There are also other methods that cache Unity API's component calls.

- `Get<T>()`: Caches `Component.GetComponents<T>()` and returns the first result.
- `Gets<T>()`: Caches `Component.GetComponents<T>()`.
- `GetChild<T>()`: Caches `Component.GetComponentsInChildren<T>()` and returns the first result.
- `GetChildren<T>()`: Caches `Component.GetComponentsInChildren<T>()`.
- `GetParent<T>()`: Caches `Component.GetComponentsInParent<T>()` and returns the first result.
- `GetParents<T>()`: Caches `Component.GetComponentsInParent<T>()`.
- `Find<T>()`: Caches `Object.FindObjectsOfType<T>()` and returns the first result.
- `FindAll<T>()`: Caches `Object.FindObjectsOfType<T>()`.

You can also specify your own expensive API call by using `Cache<T>()`.

```cs
Cache<Object>(() => new[] { this });
```

With every single method here, you can also use the optional parameter `allowNull` to specify whether it should **throw an error** if the result is null. By default, it is **false**.

```cs
GetChild<KMSelectable>(allowNull: true);
Cache<Object>(() => new[] { this }, allowNull: true);
```

Keep in mind that once a type has been cached, **it will always return the same array**.

```cs
GetAll<Component>();
FindAll<Component>(); // This returns the same array of components from Get<T>(), because the type Component already been cached by Get<T>()!
```

With this information, we can obtain an instance of the bomb module.
With this information, we can start writing the first pieces of logic in our module.

```cs
public class Foo : ModuleScript
{
    [SerializeField]
    private KMSelectable _egg;

    private void Start()
    {
        var module = Get<KMBombModule>();
    }
}
```