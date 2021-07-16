For more information about Twitch Plays, refer to the [External Mod Module Support](https://github.com/samfundev/KtaneTwitchPlays/wiki/External-Mod-Module-Support).

To implement Twitch Plays support, you need to create another script.

The script `TPScript` has a generic type. Make the type your original script type that you are implementing Twitch Plays support for...

```cs
public class TPFoo : TPScript<Foo>
```

This means "`TPFoo` is implementing Twitch Plays support for `Foo`.".

When added to the module prefab, a text field and 2 buttons appear.

- The text field `Twitch Help Message` is responsible for what gets sent as the help command. Remember that `{0}` gets replaced with the Twitch ID of the module. Fill this textbox with the help message.
- The buttons `Force Solve` and `Force Solve All` are editor-only features that run the autosolver. The button checks if the autosolver coroutine ends before the module is solved and throws an error message in the event that it does, since it is considered a mistake and Twitch Plays automatically solves the module early.

An error occurs when you inherit from this class, this is because there are a few abstract methods that need to be overriden. Hover over the error and press `ALT+ENTER` or `CTRL+.`, and implement the abstract class.

Your class should look like this...

```cs
using KeepCoding;

public class TPFoo : TPScript<Foo>
{
    public override IEnumerator ForceSolve()
    {
        throw new NotImplementedException("Todo: Implement the autosolver!");
    }

    public override IEnumerator Process(string command)
    {
        throw new NotImplementedException("Todo: Implement the command processor!");
    }
}
```

Now `IEnumerator` is a special type to return. Consider the following code...

```cs
public override IEnumerator Process(string command)
{
    yield return null;
    yield return null;
}
```

Whenever a command is run on your module, `Process` runs. The method runs until a `yield return` happens, where the value gets passed into Twitch Plays, then waits a frame.

In this case, Twitch Plays sees 2 `null`s, and that's it. The only thing this achieves is the fact that since we returned anything, we are telling `Twitch Plays` that the command was valid.

Let's split the command by space, and add a check to see if the command is formatted correctly, and then ignore the command otherwise...

```cs
public override IEnumerator Process(string command)
{
    // Split the command by spaces.
    string[] split = command.Split();

    // Check if the first part of the command isn't 'press'.
    if (!IsMatch(split[0], "press"))
        yield break;

    // Return something to indicate that the command is valid.
    yield return null;
}
```

`yield break;` will stop the `IEnumerator` and does not count as returning.

Now let's extract the value of what comes after press.

Rememeber: Do not trust user input by default, always assume the worst case!

```cs
public override IEnumerator Process(string command)
{
    string[] split = command.Split();

    if (!IsMatch(split[0], "press"))
        yield break;

    // Return something to indicate that the command is valid.
    yield return null;

    // We need to see if there are a correct number of parameters.
    if (split.Length != 2)
    {
        yield return SendToChatError(split.Length == 1 ? "You must specify an argument!" : "Too many arguments!");
        yield break;
    }

    // The parameter can only be a character long.
    if (split[1].Length != 1)
    {
        yield return SendToChatError("The parameter is too long!");
        yield break;
    }

    // The parameter can only be a character long.
    int i;

    if (!int.TryParse(split[1][0].ToString(), out int i))
    {
        yield return SendToChatError("The parameter is not a number!");
        yield break;
    }
}
```

`SendToChatError` is one of the many commands you can `yield` `return` to get Twitch Plays to do something.

Now `i` can be trusted. Let's use Unity's `WaitUntil` method to repeatedly return `null` until the condition is satisfied.

For the condition, we can access the module with `Module`, and use the `IsCorrect` property we created from Step 4.

```cs
public override IEnumerator Process(string command)
{
    string[] split = command.Split();

    if (!IsMatch(split[0], "press"))
        yield break;

    // Return something to indicate that the command is valid.
    yield return null;

    // We need to see if there are a correct number of parameters.
    if (split.Length != 2)
    {
        yield return SendToChatError(split.Length == 1 ? "You must specify an argument!" : "Too many arguments!");
        yield break;
    }

    // The parameter can only be a character long.
    if (split[1].Length != 1)
    {
        yield return SendToChatError("The parameter is too long!");
        yield break;
    }

    // The parameter can only be a character long.
    int i;

    if (!int.TryParse(split[1][0].ToString(), out int i))
    {
        yield return SendToChatError("The parameter is not a number!");
        yield break;
    }

    // This waits until the user has their digit as the last timer.
    yield return new WaitUntil(() => i == Module.TimeLeft);
    
    // Press the egg.
    yield return new[] { Module.egg };
}
```

For the autosolver, it's really easy. We just need to wait until the timer rolls around to the correct time, luckily we have already incorporated `IsCorrect`, so let's use that.

```cs
public override IEnumerator ForceSolve()
{
    yield return YieldUntil(true, () => Module.IsCorrect);
    Module.egg.OnInteract();
}
```

Keep in mind that the autosolver ignores `KMSelectable`s or `string`s and will not process them, therefore we will use `OnInteract` directly.

Another useful feature about `KeepCoding` is that when you return an `IEnumerator`, it will iterate over it and return its items before sending it to Twitch Plays. This means that we can split the method like so and it will work the same...

```cs
using KeepCoding;
using UnityEngine;

public class TPFoo : TPScript<Foo>
{
    public override IEnumerator ForceSolve()
    {
        yield return YieldUntil(true, () => Module.IsCorrect);
        Module.egg.OnInteract();
    }

    public override IEnumerator Process(string command)
    {
        string[] split = command.Split();

        if (!IsMatch(split[0], "press"))
            yield break;

        yield return PressCommand(command);
    }

    private IEnumerator PressCommand(string command)
    {
        // Return something to indicate that the command is valid.
        yield return null;

        // We need to see if there are a correct number of parameters.
        if (split.Length != 2)
        {
            yield return SendToChatError(split.Length == 1 ? "You must specify an argument!" : "Too many arguments!");
            yield break;
        }

        // The parameter can only be a character long.
        if (split[1].Length != 1)
        {
            yield return SendToChatError("The parameter is too long!");
            yield break;
        }

        yield return ParseInput(command);
    }
    
    private IEnumerator ParseInput(string command)
    {
        // The parameter can only be a character long.
        int i;

        if (!int.TryParse(split[1][0].ToString(), out int i))
        {
            yield return SendToChatError("The parameter is not a number!");
            yield break;
        }

        // This waits until the user has their digit as the last timer.
        yield return new WaitUntil(() => i == Module.TimeLeft);
    
        // Press the egg.
        yield return new[] { Module.egg };
    }
}
```