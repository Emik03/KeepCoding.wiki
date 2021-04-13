#### `Work`

`Work` is a [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) that specializes in making multithreading management within C# 4 easier.

Multithreading will allow you to run complicated code without freezing the game by bottlenecking the main thread.

It accepts 0-5 types, with an expected return type for `Work` [classes](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) with 1 or more types.

First, create a new instance of `Work`. Pass in the method, as well as a boolean for whether it should skip out on running the thread if it is already running, and the maximum number of threads that this variable can use. (It will wait until the other threads finish before taking them up)

```cs
private Work<int, int> _work;

private void Start()
{
    _work = new Work<int, int>(Increment, 
        allowSimultaneousActive: true, 
        maximumThreadsActive: 1);
}

private int Increment(int amount)
{
    for (int i = 0; i < amount; i++)
        i += 1;
    return i;
}
```

### Methods
---

To start it, you have to `yield return` the `Start()` method, meaning that this must be done in an [IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-5.0), this is because it allows us to wait until the thread is ready, and for the output to be ready as well.

### `Start()`
---

```cs
private IEnumerator StartAndWaitForThread()
{
    yield return _work.Start(1000000000);
    Log("It finished!");
}
```

You can make it run asynchronous from the main thread by starting a separate [Coroutine](https://docs.unity3d.com/2017.4/Documentation/Manual/Coroutines.html).

```cs
private IEnumerator StartThreadAndContinue()
{
    StartCoroutine(_work.Start(1000000000));
    Log("We are able to run code even if the thread is running!");
}
```

Finally, you can get the value from the thread.

```cs
private IEnumerator StartAndWaitForThread()
{
    yield return _work.Start(1000000000);
    Log("It finished, the output is {0}.".Form(_work.Result));
}
```

### `Stop`
---

Stop will instantly stop the thread.

```cs
_work.Stop();
```

#### `IsRunning` (bool)

Determines whether any thread in this [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) in running

#### `AllowSimultaneousActive` (bool)

Determines whether it should skip on starting a thread if it doesn't allow multiple.

#### `MaximumThreadsActive` (uint)

Determines the maximum number of threads it allows to be running at once within this [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes). This will make the [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) wait until `ThreadsActive` is strictly less than this value.

#### `ThreadsActive` (uint)
Counts the number of threads currently active within this [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes), and all of its overloads.

#### `Thread` ([Thread](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread?view=net-5.0))

The thread that this instance of `Work` uses.

#### `Result` (TResult)

The returned value from the most recent thread.