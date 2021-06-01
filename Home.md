## Greetings!
---

Welcome to the Wiki! The following articles should teach you most of the important things that this library offers.

To use the code from the library, you need to access the [namespace](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/namespaces/) from your [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes):
```cs
using KeepCoding;
```

The chapters are split based on the category:
1. Introduces all MonoBehaviour scripts.
2. Introduces all instanced classes.
3. Introduces all static classes.

Before diving in, remember that the XML documentation provides more specific detail to each method and property, so be sure to read those!

## General Overview
---

You can access it by typing either [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) name and then `CTRL+LEFT CLICK` on the [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) file to go to its metadata. You can click on the plus icon to view more information about each method.

Using this library, there are 2 types of scripts you'll be making as part of the module-creation process.
Both [classes](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) that you are deriving from are still [MonoBehaviours](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.html), which means that both script files should be added as [components](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html) to your module.

### `ModuleScript`
---

The first one is the module itself, which will be deriving the `ModuleScript` [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes).

```cs
using KeepCodingAndNobodyExplodes;

public class ExampleModuleScript : ModuleScript
{
    // This is where all of your code relating to the module goes, this includes handling logging, strikes/solves, and so on.
}
```

### `TPScript`
---

The second one is for Twitch Plays support, which will be deriving the `TPScript` [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes).

```cs
using KeepCodingAndNobodyExplodes;

public class ExampleModuleTPScript : TPScript<ExampleModuleScript>
{
    protected override IEnumerator ProcessTwitchCommand(string command)
    {
    }

    protected override IEnumerator TwitchHandleForcedSolve()
    {
    }
}
```

### Caching [GetComponent<T>()](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.GetComponent.html)
---

One of the most important parts about this library is understanding how it is able to access other data types.

The following 3 methods are called repeatedly within `ModuleScript`, allowing it to access data without you needing to explicitly type anything. In this Wiki, whenever you see that a method or property requires a certain data type, you do not need to declare it as a public field, or pass it in anywhere unless otherwise stated.

As part of the goal to cut down on writing repetitive lines of code, public fields that are attached to the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html) can be accessed through this script easily with either `Get<T>()` or `GetAll<T>()`.

In all of the following methods, you can optionally explicitly allow null to be the return type with the `allowNull` argument as by default it will throw an error.

### `Get<T>()`
---

`Get<T>()` is a method that will return the data type requested, acting as a [`GetComponent<T>()`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.GetComponent.html). The major difference here is that calling this method repeatedly is not inefficient because it will cache the result in a [`Dictionary`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-5.0)<[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type?view=net-5.0), [Component[]](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html)>. It will still cache every instance of the data type, but only return the first one found.

```cs
// This will get the main module selectable.
var selectable = Get<KMSelectable>();

// This will get the exact same selectable by pulling it from a dictionary.
var sameSelectable = Get<KMSelectable>();
```

### `GetAll<T>()`
---

`GetAll<T>()` does the same thing but it grabs all [components](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html) on the same [GameObject](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/GameObject.html), use this whenever you have multiple [components](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html) that you wish to grab.

```cs
// This will get every instance of type "KMAudio" from the current GameObject.
var audio = GetAll<KMAudio>(allowNull: true);
```

### `Cache<T>()`
---

`Cache<T>()` is the method that is being called by `Get<T>()` and `GetAll<T>()`, where you need to specify a method to call for caching. This method should be used whenever you need to cache the returned values of expensive methods that return a [component](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html) [array](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/).

```cs
// This will get every instance of type "Renderer" from the game object's children.
var audio = Cache<Renderer>(GetComponentsInChildren, allowNull: true);
```

**WARNING:** When using `GetAll<T>()` or `Cache<T>()`, do not assume order! If you need an [array](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/) of [components](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Component.html) in a specific order, use public fields instead!