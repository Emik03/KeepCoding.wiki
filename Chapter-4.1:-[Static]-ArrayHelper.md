### ``ArrayHelper``
---

`ArrayHelper` is a static class that takes each method from the [`Array`](https://docs.microsoft.com/en-us/dotnet/api/system.array?view=net-5.0) data type and turns them into extension methods.

The important major difference between using this class and using `System` is that void methods from `System` are replaced with returning the new array. This does mean however that the original array will not be modified.

Consider the following example.

```cs
int[] nums = new[] { 2, 3, 4, 10, 2, 91 };

Array.Sort(nums);

Debug.Assert(nums.SequenceEqual(new[] { 2, 2, 3, 4, 10, 91 }));
// The test above will pass.
```

This will sort the array, however if you use the extension method instead...

```cs
int[] nums = new[] { 2, 3, 4, 10, 2, 91 };

nums.Sort();

Debug.Assert(nums.SequenceEqual(new[] { 2, 2, 3, 4, 10, 91 }));
// The test above will fail.
```

This will not sort the array, this is because it will not modify the original array. To fix this, you can simply make an assignment.

```cs
int[] nums = new[] { 2, 3, 4, 10, 2, 91 };

nums = nums.Sort();

Debug.Assert(nums.SequenceEqual(new[] { 2, 2, 3, 4, 10, 91 }));
// The test above will pass again.
```

Understanding this crucial difference is important to make sure that you aren't making any logic errors.

To read more on the methods available, [read here](https://docs.microsoft.com/en-us/dotnet/api/system.array?view=net-5.0#methods).