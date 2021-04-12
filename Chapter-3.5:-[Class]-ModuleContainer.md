### `ModuleContainer`
---

`ModuleContainer` encapsulates both a regular and needy module. This helps to connect their similarities.

You can create one by using its constructor.

```cs
var container = new ModuleContainer(Get<KMBombModule>(), Get<KMNeedyModule>());
```

### Properties
---

#### `RequiresTimerVisibility`
Returns whether the module requires timer visibility.

#### `ModuleDisplayName`
Returns the name of the module.

#### `ModuleType`
Returns the identifier for the module.

#### `HandlePass`
Returns the method used to signify that the module has been solved.

#### `HandleStrike`
Returns the method used to signify that the module calls a strike.

#### `GetRuleGenerationSeed`
Returns the current rule generation seed. Not currently used.

#### `Regular`
Returns the regular module, if null, an exception is thrown.

#### `Needy`
Returns the needy module, if null, an exception is thrown.

#### `Module`
Returns the regular module, if null, the needy module.

### Methods
---

#### `OnActivate()`
Allows you to set the `OnActivate` delegate, this is used by the library in `Assign`.