### `DynamicAudio`
---

`DynamicAudio` is a script that addresses a problem with `KMAudio`, notably that you cannot easily stop, pause, or otherwise adjust the audio once it has started.

This class uses UnityEngine's [`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html), but will scale the volume based on the volume of the current game which is obtained from `PlayerSettings`. Because of this, it can only play one sound at most, however this can be worked around by using multiple instances.

Since this is a MonoBehaviour, add this as a component to your prefab. You will have multiple public fields.

You can explicitly cast a `DynamicAudio` as an [`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html), which simply retrieves the [`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html) property.

```cs
public DynamicAudio DynamicAudio;

private void Start()
{
    var audioSource = (AudioSource)DynamicAudio;
}
```

### Fields
---

#### `IsPlaying` (bool)
Determines if it's currently playing audio.

#### `IsMusicLayer` (bool)
Determines if it should scale the volume based on the music volume or sound volume.

#### `Volume` (float)
How loud it should play. This value will always be scaled appropriately with the game before its assigned to the volume.

#### `AudioClips` (`AudioClip[]`(https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioClip.html))
This array is used to search for a sound if a string is used. If you prefer to use strings, drag every sound you will use onto this array.

### Properties
---

#### `GameVolume` (int)
Returns the volume of the music if `IsMusicLayer` is true, and the volume of the sound otherwise. This value ranges between 0 and 100.

#### `AudioSource` ([`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html))
Returns the audio source used by this class.

### Methods
---

#### `Play()`
Plays a sound clip. You can use a string to point to its `AudioClips` field, or use any [`AudioClip`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioClip.html) to play a sound.

You can also optionally specify whether it can loop, the priority, the delay before it starts, the pitch, the time it should start playing in, and the volume.

#### `Fade()`
Fades the current volume to the new volume specified in the amount of time specified by modifying the `Volume` field.

A Coroutine is used to scale its volume, if the coroutine is already playing and another `Fade()` is called, the coroutine will restart itself.

#### `Pause()`
Pauses the audio.

#### `Stop()`
Stops the audio.

#### `Unpause()`
Unpauses the audio.