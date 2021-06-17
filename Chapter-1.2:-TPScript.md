For more information about Twitch Plays implementation, read [here](https://github.com/samfundev/KtaneTwitchPlays/wiki/External-Mod-Module-Support#advanced-implementation).

### `TPScript`
---

To take advantage of the library's Twitch Plays base [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes), you first need to create a new [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) and therefore a new file.

You will need to specify what module you are implementing Twitch Plays support for as the [generic](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/generic-type-parameters) type.

Assuming that `ExampleModuleScript` is our target, which inheits from `ModuleScript`, declare the follow [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) in a separate file as such:

```cs
public class ExampleModuleTPScript : TPScript<ExampleModuleScript>
{
}
```

An error will be received because there are 2 abstract methods that have yet to be overriden, hover over the [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) name and press either `CTRL+PERIOD` or `ALT+ENTER` and implement the abstract [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes).

```cs
public class ExampleModuleTPScript : TPScript<ExampleModuleScript>
{
    public abstract IEnumerator ProcessTwitchCommand(string command)
    {
    }

    public abstract IEnumerator TwitchHandleForcedSolve()
    {
    }
}
```

### Inspector

There are 2 custom buttons, `Force Solve` and `Force Solve All`.

- Pressing `Force Solve` runs the autosolver of the current module.
- Pressing `Force Solve All` runs the autosolver of all `KeepCoding` modules.

Unlike running the autosolver command, this one will throw an error if the module isn't solved by the end of the `IEnumerator`. This is because Twitch Plays automatically solves your module if the `IEnumerator` ends, which is considered a mistake.

### Properties and fields
---

#### `IsCancelCommand` (bool)

`IsCancelCommand` determines if it should cancel command processing. If this returns true, then stop processing the command, clean up, then do a `yield return Cancelled;` to acknowledge the cancel.

#### `IsTimeSkippable` (bool)

`IsTimeSkippable` determines if it should allow for the timer to be skipped when the module it is in, as well as any other modules that would like to skip time, are the only unsolved modules left on the bomb.

#### `IsTimeMode` (bool)

Returns whether the bomb is in Time Mode, a mode where time is gained after each solve and there is no strike counter.

#### `IsTP` (bool)

Returns whether the Twitch Plays mod is enabled.

#### `IsZenMode` (bool)

Returns whether the bomb is in Zen or Training mode, modes where the timer goes up and the bomb cannot blow up.

#### `Manual` (string)

Determines the manual's link sent when the bot sends it in the chat.

#### `Help` (string)

Property for `TwitchHelpMessage`.

#### `TwitchHelpMessage` (string)

`TwitchHelpMessage` is a serialized field, which means that you assign it from [Unity](https://unity.com/). It will work the same way as having it implemented in code.

#### `Module` (ModuleScript)

`Module` is the property that gives you access to the current module and allows you to interact/read from.

#### `AbandonModule` (List<KMBombModule>)

`AbandonModule` contains modules that it should stop processing. Currently, the only module that uses this capability is Souvenir.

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

### `IsMatch()`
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

### `OnInteractSequence()`
---

`OnInteractSequence` allows you to specify multiple button presses to be done in succession with a fixed delay between each input.

The iterator will halt immediately on a strike.

```cs
int[] buttonPresses = Enumerable.Range(0, 10).ToArray();

yield return OnInteractSequence(Module.Selectables, wait: 0.2f, indices: buttonPresses);
```

### `Evaluate<T>()`
---

`Evaluate` is meant as a ternary operator for yield returning.

You cannot use a [ternary operator](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator) if the types are different normally, unless you can use [C# 9's target-typed feature](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator), but because the Evaluate method returns an object, no casting is needed.

```cs
bool b = Random.Range(0, 1f) > 0.5f;

yield return Evaluate(b, Module.Selectable, AwardPoints(-1));
```

You can also not include a right-hand side, which defaults to null.

```cs
yield return Evaluate(b, Module.Selectable);
```

**NOTE:** Unity treates `yield return null;` as "wait until next frame", but is also used by the Twitch Plays mod to indicate that a command is valid. By yield returning null, you are surpressing the error message that the command in question doesn't exist. This isn't necessarily wrong, but keep in mind if you plan to use `Evaluate` before having verified that the string has a valid command within it.