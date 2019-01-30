`Playback` class allows to play MIDI events via an `OutputDevice` (see [[Output device|Output-device]] article). In other words it sends MIDI data to output MIDI device taking events delta-times into account. To get an instance of the `Playback` you must use its constructor passing collection of MIDI events, tempo map and output device:

```csharp
using Melanchall.DryWetMidi.Devices;
using Melanchall.DryWetMidi.Smf;
using Melanchall.DryWetMidi.Smf.Interaction;

var eventsToPlay = new MidiEvent[]
{
    new NoteOnEvent(),
    new NoteOffEvent
    {
        DeltaTime = 100
    }
};

using (var outputDevice = OutputDevice.GetByName("Output MIDI device"))
using (var playback = new Playback(eventsToPlay, TempoMap.Default, outputDevice))
{
    // ...
}
```

There are also extension methods `GetPlayback` for `TrackChunk`, `IEnumerable<TrackChunk>`, `MidiFile` and `Pattern` classes which simplify obtaining a playback object for MIDI file entities and musical composition created with [[patterns|Pattern]]:

```csharp
using (var outputDevice = OutputDevice.GetByName("Output MIDI device"))
using (var playback = MidiFile.Read("Some MIDI file.mid").GetPlayback(outputDevice))
{
    // ...
}
```

`GetDuration` method returns the total duration of a playback in the specified format.

There are two approaches of playing MIDI data: blocking and non-blocking.

### Blocking playback

If you call `Play` method of the `Playback`, the calling thread will be blocked until entire collection of MIDI events will be sent to MIDI device. Note that execution of this method will be infinite if the `Loop` property set to `true`. See [playback properties](#playback-properties) below to learn more.

There are also extension methods `Play` for `TrackChunk`, `IEnumerable<TrackChunk>`, `MidiFile` and `Pattern` classes which simplify playing MIDI file entities and musical composition created with [[patterns|Pattern]]:

```csharp
using (var outputDevice = OutputDevice.GetByName("Output MIDI device"))
{
    MidiFile.Read("Some MIDI file.mid").Play(outputDevice);

    // ...
}
```

### Non-blocking playback

Is you call `Start` method of the `Playback`, execution of the calling thread will continue immediately after the method is called. To stop playback use `Stop` method. Note that there is no `Pause` method since it useless. `Stop` leaves playback at the point where the method was called. To move to the start of the playback use `MoveToStart` method described in the [Time management](#time-management) section below.

You should be very careful with this approach and `using` block. Example below shows the case where part of MIDI data will not be played because of playback is disposed before the last MIDI event will be sent to output device:

```csharp
using (var outputDevice = OutputDevice.GetByName("Output MIDI device"))
using (var playback = MidiFile.Read("Some MIDI file.mid").GetPlayback(outputDevice))
{
    playback.Start();

    // ...
}
```

With non-blocking approach it is recommended to call `Dispose` manually after you've finished work with playback object.

After playback finished the `Finished` event will be fired. `Started` and `Stopped` events will be fired on `Start` (`Play`) and `Stop` calls respectively.

### Playback properties

Let's see public properties of the `Playback` class.

#### `Loop`

Gets or sets a value indicating whether playing should automatically start from the first event after the last one played. If you set it to `true` and call `Play` method, calling thread will be blocked forever. The default value is `false`.

#### `Speed`

Gets or sets the speed of events playing. `1.0` means normal speed which is the default. For example, to play MIDI data twice slower this property should be set to `0.5`. Pass `10.0` to play MIDI events ten times faster.

#### `NoteStopPolicy`

Gets or sets a value determining how currently playing notes should react on playback stopped (via `Stop` method). The default value is `NoteStopPolicy.Hold`. Possible values are listed in the table below:

Value | Description
----- | -----------
`Hold` | Do nothing and let notes playing.
`Interrupt` | Interrupt notes by sending corresponding _Note Off_ events.
`Split` | Split notes at the moment of playback stopped. Notes will be interrupted by sending corresponding _Note Off_ events, but when playback will be resumed, they will be played from point of split via sending _Note On_ events.

#### `IsRunning`

Gets a value indicating whether playing is currently running or not.

### Time management

You have several options to manipulate by the current time of playback:

* `GetCurrentTime`  
  Returns the current time of a playback in the specified format.
* `MoveToStart`  
  Sets playback position to the beginning of the MIDI data.
* `MoveToTime`  
  Sets playback position to the specified time from the beginning of the MIDI data. If new position is greater than playback duration, position will be set to the end of the playback.
* `MoveForward`  
  Shifts playback position forward by the specified step. If new position is greater than playback duration, position will be set to the end of the playback.
* `MoveBack`  
  Shifts playback position back by the specified step. If step is greater than the elapsed time of playback, position will be set to the start of the playback.

You don't need to call `Stop` method if you want to call any method that changes the current playback position.