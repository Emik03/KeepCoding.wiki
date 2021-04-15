### `Sound`
---

`Sound` is a class that encapsulates in-game sounds and custom sounds into one class.

There are 3 ways to create a `Sound`:

```cs
// With a string, which will set the custom property.
new Sound("CustomSound1");

// With an AudioClip, which grabs the name of the file and sets the custom property. 
// You still have to give it mod.bundle for the sound to play correctly in-game.
new Sound(AudioClip);

// With a sound from the game, which will set the game property.
new Sound(KMSoundOverride.SoundEffect.BigButtonPress);
```

You can also implicitly convert any of these types for the same result.

```cs
Sound sound = "CustomSound1";
sound = AudioClip;
sound = KMSoundOverride.SoundEffect.BigButtonPress;
```

You can explicitly cast the class, which returns the properties associated.

```cs
string custom = (string)sound;
var nullableGame = (KMSoundOverride.SoundEffect?)sound;
var game = (KMSoundOverride.SoundEffect)sound;
```

The last one will throw an exception if the value is null.

### Methods
---

#### `StopSound()`

Stops the sound from `Reference` which is a `KMAudioRef`.

### Properties
---

#### `Custom`
Contains the custom sound that plays a file from a bundle file.

#### `Reference`
The reference to the `KMAudioRef`.

#### `Game`
Contains the game sound that plays an in-game sound.