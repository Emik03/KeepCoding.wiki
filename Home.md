# Wiki

This wiki covers the basics of this library. If you need a detailed reference, refer to the [exhaustive documentation](https://github.com/Emik03/KeepCoding/blob/main/Documentation/KeepCoding.md).

It also assumes you have already installed the library, if not, refer to the [installation instructions](https://github.com/Emik03/KeepCoding/#installing).

Before starting, make sure that your classes are using this library. Write this line above your classes alongside your other usings.

```cs
using KeepCoding;
```

By the end of this wiki, you will fully understand the following code...

```cs
using KeepCoding;
using KModkit;
using System.Linq;
using UnityEngine;

public class Foo : ModuleScript
{
    [SerializeField]
    private KMSelectable _egg;

    private float Next { get { return Random.Range(0, 1f); } }

    private void Start()
    {
        Get<KMSelectable>().Assign(onInteract: 
        {
            ButtonEffect(_egg, 1, Sound.ButtonPress);

            if (TimeLeft % 10 != Get<KMBombInfo>().GetSerialNumberDigits().Last())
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

Refer to the part documents to get yourself started.