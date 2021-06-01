### `TypeHelper`

`TypeHelper` allows you to modify and return values from UnityEngine's structs, or return new instance of the library's other data types.

### Methods
---

#### `Add()`
Adds the values from any vector or color component and returns the new result.

#### `HexToColor()`
Converts a string formatted as a hexadecimal color into a [`Color32`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Color32.html).

#### `IntertwineColor()`
Returns or assigns the color that is a mix between 2 other colors.

#### `IsAnyEqual()`
Determines if any of the colors in an array match a target color.

#### `IsEqual()`
Determines if both colors have equal values.

#### `Replace()`
Replaces a value from any vector or color component and returns the new result.

#### `ToLogger()`
Wraps the arguments provided into a logger type.

#### `ToTuple()`
Converts a set of variables into the tuple type.

#### `ToRoutine()`
Wraps the method provided into a routine type.

#### `ToWork()`
Wraps the method provided into a work type.