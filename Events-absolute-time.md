`MidiEvent` has the `DeltaTime` property which provides offset from previous event in units defined by the time division of a MIDI file. But in practice it is more useful to operate by absolute times rather than relative ones. DryWetMIDI provides a way for this:

```csharp
using (var manager = new TimedEventsManager(trackChunk.Events))
{
    TimedEventsCollection timedEvents = manager.Events;

    TimedEvent firstEvent = timedEvents.First();
    firstEvent.Time = 123;

    timedEvents.Add(new TimedEvent(new InstrumentNameEvent("Guitar"), 456));
}
```

So to edit collection of events by absolute times you need to use `TimedEventsManager`. With this manager you operate by instances of the `TimedEvent` which is wrapper for `MidiEvent`. `TimedEvent` has the `Time` property holding an absolute time of the underlying event that can be accessed with the `Event` property.

```csharp
public sealed class TimedEvent : ITimedObject
{
    // ...
    public TimedEvent(MidiEvent midiEvent) { /*...*/}
    public TimedEvent(MidiEvent midiEvent, long time) { /*...*/}
    // ...
    public MidiEvent Event { get; }
    public long Time { get; set; }
    // ...
}
```

All changes made with the `TimedEventsManager` will not be saved until `SaveChanges` or `Dispose` method will be called.

Note that `TimedEventsManager` is the basic events manager provided by DryWetMIDI. There are several dedicated managers for managing special types of events. These managers built as wrappers for `TimedEventsManager`. For example, it is much more convenient to manage notes with the `NotesManager` rather than mess with instances of `NoteOnEvent` and `NoteOffEvent` through `TimedEventsManager`.

At now special managers are:

* [NotesManager](https://github.com/melanchall/drywetmidi/wiki/Notes)
* [ChordsManager](https://github.com/melanchall/drywetmidi/wiki/Chords)
* [TempoMapManager](https://github.com/melanchall/drywetmidi/wiki/Tempo-map)