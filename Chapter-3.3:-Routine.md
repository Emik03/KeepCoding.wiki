### `Routine`
---

`Routine` is a container for [Coroutines](https://docs.unity3d.com/Manual/Coroutines.html). There can be anywhere from 0 to 4 arguments.

The [constructor](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors) makes you pass in the [`IEnumerator`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-5.0) you want to run, as well as the [`MonoBehaviour`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.html) to run it from.

```cs
private Routine<int> _routine;

private void Start()
{
    _routine = new Routine(Test, this);
}

private IEnumerator Test(int i)
{
    yield return new WaitForSecondsRealtime(10);
}
```

Notice the [`this`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/this) keyword, which comes from the fact that we require an instance of a [`MonoBehaviour`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.html), in which if you're coding from `ModuleScript` will simply be itself. However, if you use a [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) that doesn't inherit from [`MonoBehaviour`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.html) (including the base [classes](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes)) then using [`this`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/this) will not work because it isn't a [`MonoBehaviour`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/MonoBehaviour.html).

### Methods
---

To start it, you can simply use the `Start()` method.

You can also specify whether it should run when it is already running at least one instance.

Every time you start a coroutine, it adds it to a queue.

```cs
// This will start the coroutine.
_routine.Start(1);

// This will attempt to start the coroutine, but since it is already running, it will not run.
_routine.Start(5, allowSimultaneousRuns: false);

// This will start the coroutine, even though it's running already.
_routine.Start(3);
```

You can restart a coroutine.

```cs
// This will restart the first coroutine on the queue.
_routine.Restart(10);

// This will restart all coroutines on the queue.
_routine.RestartAll(10);
```

You can start or restart a coroutine depending on whether it is currently having one.

```cs
_routine.StartOrRestart();
```

You can stop a coroutine.

```cs
// This will stop the first coroutine on the queue.
_routine.Stop();

// This will stop all coroutines on the queue.
_routine.StopAll();
```

### Properties
---

#### `IsRunning` (bool)

Determines whether any coroutine is currently running.

#### ``Coroutines`` ([List](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-5.0)<[Coroutine](https://docs.unity3d.com/2017.4/Documentation/Manual/Coroutines.html)>)

The list containing all coroutines that are active.