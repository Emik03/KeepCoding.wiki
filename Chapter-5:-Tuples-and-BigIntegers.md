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

### `BigInteger`

`BigInteger` is a data type that can store numbers far larger than long or ulong by using an internal [array](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/) to store the values.

You can create a `BigInteger` from its [constructor](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors), which allows numbers, strings, and [arrays](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/).

```cs
var bigInteger = new BigInteger(123456789);
bigInteger = new BigInteger("-987654321");
bigInteger = new BigInteger(new[] { -1, 2, 3, 4, 5, 6, 7, 8, 9, 8, 7, 6, 5, 4, 3, 2, 1 });
```

You can implicitly cast variables to BigInteger as well.

```cs
bigInteger = 123456789;
bigInteger = "-987654321";
bigInteger = new[] { -1, 2, 3, 4, 5, 6, 7, 8, 9, 8, 7, 6, 5, 4, 3, 2, 1 };
```

You can explicitly cast BigInteger to a number, however this will throw an exception if the BigInteger cannot be casted if it exceeds past the minimum or maximum value of the type.

```cs
int i = (int)bigInteger;
ulong u = (ulong)bigInteger;
```

You can determine equality and comparison.

```cs
bool b = (bigInteger)2 != (bigInteger)-2;
b = (bigInteger)2 > (bigInteger)-2;
b = (bigInteger)2 >= (bigInteger)-2);
```

You can add, subtract, multiply, divide, and modulo.

```cs
bigInteger = ((((new BigInteger(7) + 6) - 5) * 4) / 3) % 2;
```

You can calculate rem-euclid modulo (proper negative modulo).

```cs
bigInteger = bigInteger.Modulo(10);
```

You can create a deep copy of the `BigInteger`.

```cs
var otherBigInteger = bigInteger.Clone();
```

You can determine if it's within a range.

```cs
b = bigInteger.IsInRange(2, 2);
b = bigInteger.IsInRange(bigInteger.Zero, bigInteger.One);
```

You can determine the length, upperbound, lowerbound, and whether or not it is negative with properties.

```cs
b = bigInteger.IsNegative;
i = bigInteger.Length;
i = bigInteger.GetLowerBound;
i = bigInteger.GetUpperBound;
```

You can `ToString()` it.

```cs
string str = bigInteger.ToString();
```

You can return the [array](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/) in the event that `ToString()` cannot (when it exceeds 2048 digits).
It will be a copy, and not referenced to the original `BigInteger`.
```cs
sbyte[] arr = bigInteger.Value;
```

You can index into a `BigInteger`, which treats it like an [array](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/).
```cs
i = ++bigInteger[2];
```