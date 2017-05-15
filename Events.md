MIDI data is stored in a MIDI file as *events*. Events are placed inside track chunks and can be of three types:
* [Channel events](https://github.com/melanchall/drywetmidi/wiki/Channel-events)
* [Meta events](https://github.com/melanchall/drywetmidi/wiki/Meta-events)
* [System exclusive events](https://github.com/melanchall/drywetmidi/wiki/Sysex-events)

Image below shows the class diagram of event types in the DryWetMIDI:

![Events class diagram](https://github.com/melanchall/drywetmidi/blob/develop/DryWetMidi/ClassDiagrams/EventsClassDiagram.png)

```MidiEvent``` is the base class which represents a MIDI event. It has one public property ```DeltaTime```. Delta-time is the offset from the previous event. If the first event in a track chunk occurs at the very beginning of a track, or if two events occur simultaneously, a delta-time of zero is used. Delta-time is in some fraction of a beat (or a second, for recording a track with SMPTE times), as specified by the file's time division.

```csharp
public abstract class MidiEvent : ICloneable
{
    // ...
    public long DeltaTime { get; set; }
    // ...
}
```

Event classes implement [```ICloneable```](https://msdn.microsoft.com/library/system.icloneable(v=vs.110).aspx) interface. To support it every non-abstract class derived from the ```MidiEvent``` must implement the ```CloneEvent``` protected method.

```csharp
protected abstract MidiEvent CloneEvent();
```

All event classes provide three methods for equality comparison:

```csharp
// Standard method.
public override bool Equals(object obj)

// Additional Equals method with parameter of specific event type.
// For any derived class this parameter has the type of containing class.
public bool Equals(MidiEvent midiEvent)

// Method to perform equality comparison where the second parameter
// tells whether or not to take delta-time into an account. For any
// derived class the first parameter has the type of containing class.
public bool Equals(MidiEvent midiEvent, bool respectDeltaTime)
```