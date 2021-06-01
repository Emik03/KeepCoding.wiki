### `Logger`
---

`Logger` is a method that allows you to log things without having to format a name at the start of every log.

It also can print iterators directly.

`Logger` will require a name, use either the string constructor to set the name directly, or the type to set the name to the name of the type.

```cs
var logger = new Logger("TestString", showId: false);
var logger = new Logger(typeof(ModuleScript), showId: true);
```

The name cannot be `null` or equal to `KeepCoding`.

In order to take the methods in logging and put it in declaring type, inherit your class/struct with the interface `IDump` and `ILog` for whichever method you like.

Press ALT+Enter on the error and choose to implement the methods with a field/property of `Logger`.

`showId` determines whether or not it should show the Id in logging.

### `Properties`
---

#### `Id`

The unique Id of the current type. The type internally stores a `Dictionary<string, int>` where the string is the name and the integer is the last instantiation value.

#### `Name`

The name of the logger.

### `Methods`
---

#### `Dump()`

Logs a message in detail, using reflection.

This should only be used for debugging purposes.

#### `Equals()`

Determines whether itself and another object is equal, which is based on comparing `Name` and `Id`.

#### `Log()`

Logs a message in the format `[{NAME} {ID?}] {MESSAGE}` where `NAME` is the name given, `Id` is the unique Id of the instance which will only show up if `showId` was set to true in the constructor, and `MESSAGE` is the message, which will also have each variable unwrapped. This means that iterators will automatically be formatted correctly.

#### `LogMultiple()`

Logs multiple messages separately.
