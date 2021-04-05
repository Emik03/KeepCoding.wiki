Using this library, there are 2 types of scripts you'll be making as part of the module-creation process.
Both classes that you are deriving from are still MonoBehaviours, which means that both script files should be added as components to your module.

### `ModuleScript`

The first one is the module itself, which will be deriving the `ModuleScript` class.

```cs
using KeepCodingAndNobodyExplodes;

public class ExampleModuleScript : ModuleScript
{
    // This is where all of your code relating to the module goes, this includes handling logging, strikes/solves, and so on.
}
```

### `TPScript`

The second one is for Twitch Plays support, which will be deriving the `TPScript` class.

You will receive errors about missing overrides, simply hover over the class file, press **CTRL+PERIOD** and apply the missing methods.
You need to also specify the type of the module's script. This is needed because the script file as well as your implementation needs a reference to the original module, which can be accessed using the `Module` property.

```cs
using KeepCodingAndNobodyExplodes;

public class ExampleModuleTPScript : TPScript<ExampleModuleScript>
{
    protected override IEnumerator ProcessTwitchCommand(string command)
    {
        /* 
            "Module" exists as part of the TPScript.
            Because our module derives from TPScript, we can access the Log and Solve method.
        */
        Module.Log("User has typed " + command);
    }

    protected override IEnumerator TwitchHandleForcedSolve()
    {
        Module.Solve("TwitchPlays has declared an auto-solve.");
    }
}
```