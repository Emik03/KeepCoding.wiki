> "Press the egg when the last digit of the timer is equal to the last digit of the serial number."

Looking back on the rule, we see that we need to obtain the bomb's time, and the last digit of the serial number.

Getting the serial number is pretty simple, as it is part of `KMGameInfo` and is part of the same game object as this script, `Get<T>()` can be used...

```cs
// Obtain the KMGameInfo.
var gameInfo = Get<KMGameInfo>();

// Obtain the serial number digits.
var numbers = gameInfo.GetSerialNumberDigits();

// Obtain the last digit of the serial number, using System.Linq.
var lastDigit = numbers.Last();
```

To get the bomb timer, it is a lot simpler. `ModuleScript` already has a property named `TimeLeft` which describes the amount of seconds remaining, rounded down.

Therefore, to see if both the last digit of the serial number and the last digit of the bomb's timer are the same, we can use this comparison...

```cs
bool isCorrect = TimeLeft % 10 != Get<KMBombInfo>().GetSerialNumberDigits().Last();
```

Next, we have `Log()`, which allows you to log something...

```cs
Log("Test"); // Logs "[Foo #1] Test"

Log("Test {0}", 0); // Logs "[Foo #1] Test 0"

Log(new[] { 1, 2, 3, 4, 5 }); // Logs "[Foo #1] 1, 2, 3, 4, 5"
```

Logging is common as it allows both the user to understand their mistakes, and give additional information to you for debugging.

You can even use the extension method `Call<T>()` as a quick-and-dirty way of viewing the value of something.

```cs
new int[][] { new[] { 1 }, new[] { 2 } }.Call(); // Logs "1, 2"
```

Then the most important part, `Solve()` and `Strike()`.

You use `Solve()` when a module is declared as finished, and `Strike()` to punish a user for a mistake.

You can pass in a string to log something as well.

```cs
Strike("Incorrect input!");

Solve("Correct input!");
```

Now our class looks like this. The `internal` keyword will be useful to get `TP` to access this variable.

```cs
using KeepCoding;
using KModkit;
using System.Linq;
using UnityEngine;

public class Foo : ModuleScript
{
    internal bool IsCorrect { get { return TimeLeft % 10 == Get<KMBombInfo>().GetSerialNumberDigits().Last(); } }

    [SerializeField]
    private KMSelectable _egg;

    private void Start()
    {
        Get<KMSelectable>().Assign(onInteract: HandleInteract);
    }

    private void HandleInteract()
    {
        if (!IsCorrect)
        {
            Strike("egg was pressed wrong :(");
            return;
        }

        Solve("egg was pressed right :)");
    }
}
```