![Events class diagram](https://github.com/melanchall/drywetmidi/blob/develop/DryWetMidi/ClassDiagrams/EventsClassDiagram.png)

## MidiEvent

```csharp
public abstract class MidiEvent : ICloneable
{
    // ...
    public long DeltaTime { get; set; }
    // ...
    protected abstract MidiEvent CloneEvent();
    // ...
}
```