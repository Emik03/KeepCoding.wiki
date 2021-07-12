Now that we have access to the `KMSelectable`, a natural next step is to subscribe to one of its events.

Normally this is done by the following...

```cs
private void Start()
{
    // Anonymous method
    GetComponent<KMSelectable>.OnInteract += delegate
    {
        return false;
    };

    // Dedicated method
    GetComponent<KMSelectable>.OnInteract += Bar;
}

private KMSelectable.OnInteractHandler Bar()
{
    return false;
}
```

`KeepCoding` has an extension method for every `KMFramework`-type with events, in the form of `Assign()`.

Consider the following example...

```cs
private void Start()
{
    // Anonymous method
    Get<KMSelectable>().Assign(onInteract: () => 
    {
    });

    // Dedicated method
    Get<KMSelectable>().Assign(onInteract: Foo);
}

private void Foo()
{
}
```

Notice how there is no boolean return. This is because `KeepCoding` implictly returns true/false depending on the state of the `KMSelectable`.

- If the `KMSelectable` has no children, it returns false, and the `KMSelectable` acts as a button.
- If the `KMSelectable` has any children, it returns true, and the `KMSelectable` acts as a module.

Normally this is correct in most cases, but if you do need to specify, you can use the optional parameter `overrideReturn` to override the return.

```cs
// Regardless of children, this KMSelectable acts as a button.
Get<KMSelectable>.Assign(overrideReturn: true, onInteract: Foo);
```

With this information, we can start writing the first pieces of logic in our module. The `internal` keyword is for later when we implement Twitch Plays support.

```cs
using KeepCoding;
using System;
using UnityEngine;

public class Foo : ModuleScript
{
    [SerializeField]
    internal KMSelectable egg;

    private void Start()
    {
        egg.Assign(onInteract: HandleInteract);
    }

    private void HandleInteract()
    {
        throw new NotImplementedException("Todo: Add something that will happen when a user presses the egg!");
    }
}
```