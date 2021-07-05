### `AudioScript`
---

`AudioScript` (formelly DynamicAudio) is a script that addresses a problem with `KMAudio`, notably that you cannot easily pause or adjust the audio while playing.

This class uses UnityEngine's [`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html), but will scale the volume based on the volume of the current game which is obtained from `PlayerSettings`. Because of this, it can only play one sound at most, however this can be worked around by using multiple instances.

Since this is a MonoBehaviour, add this as a component to your prefab. You will have multiple public fields.

You can explicitly cast a `AudioScript` as an [`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html), which simply retrieves the [`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html) property.

```cs
public AudioScript AudioScript;

private void Start()
{
    var audioSource = (AudioSource)AudioScript;
}
```

### Fields
---

#### `IsPlaying` (bool)
Determines if it's currently playing audio.

#### `IsMusic` (bool)
Determines if it should scale the volume based on the music volume or sound volume.

#### `AudioClips` (`AudioClip[]`(https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioClip.html))
This array is used to search for a sound if a string is used. If you prefer to use strings, drag every sound you will use onto this array.

### Properties
---

#### `IsMuted` (bool)
Determines whether the `AudioSource` is muted.

#### `IsPlaying` (bool)
Determines whether the `AudioSource` is playing.

#### `Game` (int)
Returns the volume of the music if `IsMusicLayer` is true, and the volume of the sound otherwise. This value ranges between 0 and 100.

#### `Relative` (float)
Returns the current volume that is being set to.

#### `Volume` (float)
The volume of the source.

#### `AudioClips` ([`AudioClip[]`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioClip.html))
All of the audio clips that are able to be played.

#### `AudioSource` ([`AudioSource`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioSource.html))
Returns the audio source used by this class.

### Methods
---

#### `Play()`
Plays a sound clip. You can use a string to point to its `AudioClips` field, or use any [`AudioClip`](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/AudioClip.html) to play a sound.

You can also optionally specify whether it can loop, the priority, the delay before it starts, the pitch, the time it should start playing in, and the volume.

#### `PlayStackable()`

Plays a sound clip, identical to `Play()`.

Multiple sounds can be played at once, however no sound from this method can be stopped, or muted, and will not adjust volume.

#### `Fade()`

Fades the current volume to the new volume specified in the amount of time specified by modifying the `Volume` field.

A Coroutine is used to scale its volume, if the coroutine is already playing and another `Fade()` is called, the coroutine will restart itself.

#### `Pause()`
Pauses the audio.

#### `Stop()`
Stops the audio.

#### `Unpause()`
Unpauses the audio.