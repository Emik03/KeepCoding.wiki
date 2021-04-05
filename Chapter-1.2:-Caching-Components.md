One of the most important parts about this library is understanding how it is able to access other data types.

The following 3 methods are called repeatedly within `ModuleScript`, allowing it to access data without you needing to explicitly type any. In this Wiki, whenever you see that it "requires" a certain data type, you do not need to declare it as a public field, or pass it in anywhere unless otherwise stated.

As part of the goal to cut down on writing repetitive things, public fields that are attached to the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html) can be accessed through this script very easily with either `Get<T>()` or `GetAll<T>()`.

In all of the following methods, you can optionally explicitly allow null to be the return type with the `allowNull` argument as by default it will throw an error.

### `Get<T>()`

`Get<T>()` is a method that will return the data type requested, acting as a `GetComponent<T>()`. The major difference here is that calling this method repeatedly is not inefficient because it will cache the result in a `Dictionary<Type, Component[]>`. It will still cache every instance of the data type, but only return the first one found.

```cs
// This will get the main module selectable.
var selectable = Get<KMSelectable>();

// This will get the exact same selectable by pulling it from a dictionary.
var sameSelectable = Get<KMSelectable>();
```

Equivalent to `GetComponent<T>()`.

### `GetAll<T>()`

`GetAll<T>()` does the same thing but it grabs all components on the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html), use this whenever you have multiple components that you wish to grab.

```cs
// This will get every instance of "KMAudio" from the current GameObject.
var audio = GetAll<KMAudio>(allowNull: true);
```

Equivalent to `GetComponents<T>()`.

### `Cache<T>()`

`Cache<T>()` is the method that is being called by `Get<T>()` and `GetAll<T>()`, where you need to specify a method to call for caching. This method should be used whenever you need to cache the returned values of expensive methods that return `Component[]`.

```cs
// This will get every instance of "KMAudio" from the current GameObject.
var audio = Cache<Renderer>(GetComponentsInChildren, allowNull: true);
```

**WARNING:** When using `GetAll<T>()` or `Cache<T>()`, do not assume order! If you need an array of components in a specific order, use public fields!