### ```Helper```
---

`Helper` brings a lot of quality of life additions to make modding easier.

### Constants
---

#### `Flags` ([BindingFlags](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.bindingflags?view=net-5.0))
If you plan to grab information from another module and you aren't sure of its accessibility or declaration, you can use this constant.

Value: `BindingFlags.IgnoreCase | BindingFlags.DeclaredOnly | BindingFlags.Instance | BindingFlags.Static | BindingFlags.Public | BindingFlags.NonPublic`

#### `Alphanumeric` (string)
Contains the alphanumeric set, also known as base-62.

Value: `"0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"`

#### `Decimal` (string)
Contains the decimal set, also known as base-10.

Value: `"0123456789"`

#### `Binary` (string)
Contains the binary set, also known as base-2.

Value: `"01"`

### Methods
---

#### `AssertIfNotNullOrEmpty()`
Takes in an array or string, and throws an exception if the parameter passed in is null or empty.

#### `BaseToLong()`
Takes any string and converts it to base-10 number encoded as a 64-bit integer. The base characters have to be provided, or a base number.

#### `LongToBase()`
Takes any long value and converts it to a specified base, the specified base being the base characters provided, or a base number.

#### `Base()`
Uses `BaseToLong` and `LongToBase` to convert any base from any other base.

#### `NameOfVariable<T>()`
Returns the name of the variable, or if it cannot be obtained, the value itself. This is used by the library in `Dump()`.

You have to encapsulate the variable in a lambda expression, like so:
```cs
var foo = "test";

Helper.NameOfVariable(() => foo); // "foo"
```

#### `Unwrap()`
Deconstructs any object into smaller components. If `getVariables` is set to true, then it will use reflection to peek into its properties and fields.

#### `GetAllValues<T>()`
Returns all fields and properties found within the object specified. This is used by the library in `Unwrap()`.

#### `SetOrReplace<T>()`
Sets or replaces the value of a dictionary with type `<T, int>`, with a given function.

This allows you to safely increment a dictionary without having to assign the key first.
```cs
var dictionary = new Dictionary<string, int>();
dictionary.SetOrReplace("testKey", i => ++i);
```

#### `Call<T>()`
Logs and returns the argument. The original argument will not be modified.

This can be used for debugging, or for calling things within the same line.

```cs
var a = false.Call(); // false
Debug.Log(a); // false
```

You can also invoke a method. This can be used for debugging, or for calling things within the same line.

```cs
var a = (2 + 1).Call(i => Debug.Log(++i)); // 4
Debug.Log(a); // 3
```

You can also use an array and pass in indices.

```cs
var a = new[] { 2, 3 }.Call((i, j) => Debug.Log(i + j)); // Logs 2 then 4
```

#### `Apply<TInput, TOutput>()`
Allows you to modify and return any variable with an anonymous function.

```cs
int i = true.Apply(b => b ? 1 : 0);
```

#### `ElementAtWrap<T>()`
Returns the element of an array, allowing the index to wrap around.

```cs
Debug.Log(new[] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 }.ElementAtWrap(-1)); // 9
```

#### `FirstValue<T>()`
Returns the first element which doesn't return null, or null if all of them return null.

```cs
var a = new object[] { null, null, 2, null, 3, 4, null };
Debug.Log(a.FirstValue(n => n)); // 2
```

#### `LastValue<T>()`
Returns the last element which doesn't return null, or null if all of them return null.

```cs
var a = new object[] { null, null, 2, null, 3, 4, null };
Debug.Log(a.FirstValue(n => n)); // 4
```

#### `For<T>()`
Iterates over an array and passes in each index for an [`Action<T1, T2>`](https://docs.microsoft.com/en-us/dotnet/api/system.action-2?view=net-5.0).

#### `Backwards<T>()`
Reverses a list and returns the new list. The reason for the odd name is because it conflicts with the preexisting `.Reverse()` method.

#### `Replace<T>()`
Replaces an index in the source and returns the result.

#### `ToIEnumerable()`
Converts an [`IEnumerator`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-5.0) to an [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=net-5.0).

#### `Slice<T>()`
Returns a slice of the source.

#### `GetMethodInfo<T>()`
Returns the method info from an expression. Currently unused.

#### `HasComponent<T>()`
Evaluates whether a game object has a specific component.

#### `IsIndexNull<T>()`
Determines if the array is null, the index is out of range, or the index is pointing into a null value.

#### `IsInRange()`
Determines if the number is in range of the minimum and maximum.

#### `IsIterator<T>()`
Determines if the type of item is a [`string`](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=net-5.0), [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=net-5.0), or [`IEnumerator`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-5.0).

#### `IsNullOrEmpty()`
Determines if the array or string is null or empty.

#### `IsParent()`
Determines if the `KMSelectable` has any children.

#### `RandomBoolean()`
Returns a random boolean.

#### `ToNumber()`
Returns the character as a number.

#### `ToLower()`
Returns the character as lowercase invariant.

#### `ToUpper()`
Returns the character as uppercase invariant.

#### `DigitalRoot()`
Returns the digital root of the number provided, which is obtained by repeatedly getting the sum of all digits until 1 digit remains.

#### `GetUpperBound()`
Gets the upper bound of a string or array.

#### `GetLowerBound()`
Gets the lower bound of a string or array. Usually this is 0, however unmanaged code could theoretically return other values.

#### `LengthOrDefault()`
Returns the length of the array, or if null, 0.

#### `Logger()`
Returns a log function depending on the `LogType` that was passed in.

#### `MemberCount<T>()`
Returns the number of members in an enum.

#### `Modulo()`
Returns the rem-euclid modulo which properly calculates modulo for negative numbers.

#### `ToNumbers()`
Converts an array of any type to numbers. If it fails, whether that be from any specified constraint, or from a parsing error, it returns null.

This is most often used for Twitch Plays support to parse user's inputs.

#### `Ranges()`
Returns an array of random numbers between a specified range with a specified length.

#### `Form()`
Formats a string, shorthand for `string.Format()`.

#### `ToOrdinal()`
Converts a number to the ordinal equivalent.

#### `UnwrapToString<T>()`
Unwraps the object using `Unwrap()`, and conjoins the result into one string.

#### `Flatten<T>()`
Flattens an array with nested arrays into one long array.

#### `Append<T>()`
Appends an element in an array.

#### `Prepend<T>()`
Prepends an element in an array.

#### `Include<T>()`
Returns the array with only the indices specified.

#### `Exclude<T>()`
Returns the array excluding the indices specified.

#### `Indistinct<T>()`
Returns only elements that are repeated more than once.

#### `GetValues<T>()`
Returns all values from an enum as an array.

#### `NullCheck<T>()`
Checks for null of the argument provided, and will throw on null a [`NullReferenceException`](https://docs.microsoft.com/en-us/dotnet/api/system.nullreferenceexception?view=net-5.0), or a `NullIteratorException` if the argument `isArray` is set to true.

#### `InsertNewlines()`
Adds line breaks to a string, best used for `TextMesh` to not require adding line breaks manually to long stretches of text.

#### `Split()`
Identical to [`string.Split()`](https://docs.microsoft.com/en-us/dotnet/api/system.string.split?view=net-5.0), except a string can be passed in instead of creating a character array.

#### `SplitBy<T>()`
Splits an [`IEnumerable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-5.0) in two based on the function that is provided, where true will put it in the first item of the tuple and false on the second. Both [`IEnumerable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-5.0)s are guaranteed to be empty.

#### `Suppress()`
Takes an [Action](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=net-5.0) and calls it around a try-catch, you can specify the types of [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-5.0)s it should catch.

#### `Suppress<T>()`
Same as `Suppress()`, except it takes a [Func<T>](https://docs.microsoft.com/en-us/dotnet/api/system.func-1?view=net-5.0).