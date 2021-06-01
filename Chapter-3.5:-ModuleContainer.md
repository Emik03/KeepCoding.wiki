### `ModuleContainer`
---

`ModuleContainer` encapsulates both a regular and needy module. This helps to connect their similarities.

You can create one by using either constructors.

```cs
var container = new ModuleContainer(Get<KMBombModule>(true), Get<KMNeedyModule>(true)); // KMBombModule, KMNeedyModule
var container = new ModuleContainer(this); // Component (does GetComponent)
```

You can implicitly cast `KMBombModule` and `KMNeedyModule` into this type, which will simply create a new instance of the class.

```cs
ModuleContainer container = Get<KMBombModule>();
container = Get<KMNeedyModule>();
```

You can explicitly cast this class to `KMBombModule` and `KMNeedyModule`, which will simply return the property in which its stored.

```cs
var regular = (KMBombModule)container;
var needy = (KMNeedyModule)container;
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