### Greetings!
---

Welcome to the Wiki! The following articles should teach you most of the important things that this library offers.

To use the code from the library, you need to access the [namespace](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/namespaces/) from your [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes):
```cs
using KeepCodingAndNobodyExplodes;
```

Read about the various features by selecting the respective category on the table of contents from the right.

Before diving in, note that `ArrayHelper`, `Helper`, and `StructHelper` are [classes](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) for extension methods, and the documentation for them is within the XML documentation.

- `ArrayHelper` takes everything from the [`Array`](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=net-5.0) data type and turns its static methods into extension methods, and replacing void methods with returning the original [array](https://docs.microsoft.com/en-us/dotnet/api/system.action?view=net-5.0), which also means that you can nest multiple actions into one.

- `Helper` has extension methods that offer common things done in modules, such as base conversion, and expanding the functionality of [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-5.0)s.

- `StructHelper` has extension methods that allow you to modify and return `Color` and `Vector` structs, replacing only the values you put in.

You can access it by typing either [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) name and then `CTRL+LEFT CLICK` on the [class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes) file to go to its metadata. You can click on the plus icon to view more information about each method.