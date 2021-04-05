For more information about Twitch Plays implementation, read [here](https://github.com/samfundev/KtaneTwitchPlays/wiki/External-Mod-Module-Support#advanced-implementation).

### Implementing `TPScript`
---

To take advantage of the library's Twitch Plays base [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes), you first need to create a new [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes).

You will need to specify what module you are implementing Twitch Plays support for as the [generic](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/generic-type-parameters) type.

```cs
public class ExampleModuleScript : ModuleScript { /* ... */ }

public class ExampleModuleTPScript : TPScript<ExampleModuleScript>
{
}
```

An error will be received because there are 2 abstract methods that have yet to be overriden, hover over the [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) name and press either `CTRL+PERIOD` or `ALT+ENTER` and implement the abstract [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes).

```cs
public class ExampleModuleTPScript : TPScript<ExampleModuleScript>
{
    protected abstract IEnumerator ProcessTwitchCommand(string command)
    {
    }

    protected abstract IEnumerator TwitchHandleForcedSolve()
    {
    }
}
```

### Properties and fields
---

`TPScript` has the fields `TimeModeActive`, `TwitchPlaysActive`, `TwitchPlaysSkipTimeAllowed`, `TwitchShouldCancelCommand`, `ZenModeActive`, and `TwitchAbandonModule` which is all documented from the [repository](https://github.com/samfundev/KtaneTwitchPlays/wiki/External-Mod-Module-Support#advanced-implementation) mentioned earlier.

`TwitchHelpMessage` is a public field, which means that you assign it from [Unity](https://unity.com/). It will work the same way as having it implemented in code.

`Module` is the property that gives you access to the current module and allows you to interact/read from.

## (Don't) Yield return strings

There are methods and constants to use for yield returning strings both for built-in documentation and to prevent misspelling a query.

Everything that is able to be processed by the Twitch Plays mod has a respective constant if it does not have any parameters, and a method if they do.

For more specific details, refer to the XML documentation on each method.

```cs
// BAD
yield return "solve";
yield return "awardpoints 2";

// GOOD
yield return Solve;
yield return AwardPoints(2);
```

### `IsMatch`
---

`IsMatch` is best used for checking parameters, and is a simplified [regex](https://docs.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex?view=net-5.0) check by including the common `RegexOptions.IgnoreCase | RegexOptions.CultureInvariant` and surrounding the regex with `^\s*`command`\s*$`.

Both of these can be overriden by setting `options` to something else, and `lenient` to false, respectively.

```cs
string[] split = command.Split();

if (IsMatch(split[0], press))
{
    // Regex passed.
}

if (IsMatch(split[0], press, lenient: false, options: RegexOptions.None))
{
    // Regex passed.
}
```

### `OnInteractSequence`
---

`OnInteractSequence` allows you to specify multiple button presses to be done in succession with a fixed delay between each input.

The iterator will halt immediately on a strike.

```cs
int[] buttonPresses = Enumerable.Range(0, 10).ToArray();

yield return OnInteractSequence(Module.Selectables, wait: 0.2f, indices: buttonPresses);
```

### `Evaluate`
---

`Evaluate` is meant as a ternary operator for yield returning.

You cannot use a [ternary operator](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator) if the types are different normally, but because the Evaluate method returns an object, no casting is needed.

```cs
bool b = Random.Range(0, 1f) > 0.5f;

yield return Evaluate(b, Module.Selectable, AwardPoints(-1));
```

You can also not include a right-hand side, which defaults to null.

```cs
yield return Evaluate(b, Module.Selectable);
```

**NOTE:** Keep in mind that `yield return null;` means that the command is valid, but any additional null returns won't not do anything.