Next, let's add a little but more production value.

If we want to play a sound, we can do so with `PlaySound()`. This allows for both custom sounds, and in-game sounds...

```cs
// Plays both "YourCustomSound" and the in-game sound that plays from the The Button when it is pressed down.
PlaySound("YourCustomSound", Sound.BigButtonPress);
```

`PlaySound()` returns `KMAudioRef`, meaning you also have the ability to stop the sounds if you want.

Keep in mind that if the Master Audio channel is receiving a lot of sounds, some sounds may be skipped, so it does not guarantee a populated array...

```cs
var sound = PlaySound("YourCustomSound");

if (sound.Length == 1)
    sound[0].StopSound();
```

A very common thing to do is to play a sound and shake the bomb from a selectable. This already has a dedicated method called `ButtonEffect()`...

```cs
// Shakes the bomb with intensity 2 with the source being the selectable, and plays "Test" with the source being from the selectable.
ButtonEffect(Get<KMSelectable>(), 2, "Test");
```

Now for the egg, we declare a property that returns a random number...

```cs
private float Next { get { return Random.Range(0, 1f); } }
```

...and make the egg go in that direction...

```cs
_egg.GetComponent<RigidBody>().velocity = new Vector3(Next, Next, Next);
```

After inserting all of that, we now have a finished module.

```cs
using KeepCoding;
using KModkit;
using System.Linq;
using UnityEngine;

public class Foo : ModuleScript
{
    internal bool IsCorrect { get { return TimeLeft % 10 == Get<KMBombInfo>().GetSerialNumberDigits().Last(); } }

    private float Next { get { return Random.Range(0, 1f); } }

    [SerializeField]
    private KMSelectable _egg;


    private void Start()
    {
        Get<KMSelectable>().Assign(onInteract: HandleInteract);
    }

    private void HandleInteract()
    {
        ButtonEffect(_egg, 1, Sound.ButtonPress);

        if (!IsCorrect)
        {
            Strike("egg was pressed wrong :(");
            return;
        }

        _egg.GetComponent<RigidBody>.velocity = new Vector3(Next, Next, Next);

        PlaySound(Sound.CorrectChime);
        Solve("egg was pressed right :)");
    }
}
```

You can alternatively merge the `HandleInteract()` into `Start()`...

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

    private float Next { get { return Random.Range(0, 1f); } }

    private void Start()
    {
        Get<KMSelectable>().Assign(onInteract: 
        {
            ButtonEffect(_egg, 1, Sound.ButtonPress);

            if (!IsCorrect)
            {
                Strike("egg was pressed wrong :(");
                return;
            }

            _egg.GetComponent<RigidBody>.velocity = new Vector3(Next, Next, Next);

            PlaySound(Sound.CorrectChime);
            Solve("egg was pressed right :)");
        });
    }
}
```