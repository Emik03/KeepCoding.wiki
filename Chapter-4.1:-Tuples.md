### `Tuple`

`Tuple` is a type with 4 overloads, containing 1-4 types.

You can create a tuple by utilizing the [constructor](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors).

```cs
int a = 2;
string b = "someText";

var tuple = new Tuple<int, string>(a, b);
```

You can also create a tuple with an extension method.

```cs
var tuple = a.ToTuple(b);
```

You can read/write the tuple's items by accessing the properties.

```cs
Debug.Log(tuple.Item2); // Read
tuple.Item1++; // Write
```

You can compare tuples directly, which compares the items individually.

```cs
if (tuple == a.ToTuple(b))
{
    // Always true, because even though they are not the same instance, all items have the same values.
}
```

You can return all items as an [array](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/).

```cs
object[] items = tuple.ToArray;
```

You can index into the tuple, though you have to sacrifice a bit of type safety.

```cs
tuple[1] *= 20;
```

Applying `ToString()` to Tuple will automatically concatenate all items, with the separation " ".

```cs
Debug.Log(tuple.ToString()); // "someText 60"
```