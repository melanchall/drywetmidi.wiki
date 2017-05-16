System exclusive (sysex) event is used to specify a MIDI system exclusive message, either as one unit or in packets, or as an "escape" to specify any arbitrary bytes to be transmitted. MIDI file can contain following sysex events:

* Normal
* Escape

The class diagram below shows system exclusive event types in the DryWetMIDI:

![SysEx events class diagram](https://github.com/melanchall/drywetmidi/blob/develop/Images/ClassDiagrams/SysExEventsClassDiagram.png)

```csharp
public abstract class SysExEvent : MidiEvent
{
    // ...
    public bool Completed { get; }
    public byte[] Data { get; set; }
    // ...
}
```

### Normal

```csharp
public sealed class NormalSysExEvent : SysExEvent
{
    // ...
    public NormalSysExEvent() { /*...*/ }
    public NormalSysExEvent(byte[] data) { /*...*/ }
    // ...
}
```

### Escape

```csharp
public sealed class EscapeSysExEvent : SysExEvent
{
    // ...
    public EscapeSysExEvent() { /*...*/ }
    public EscapeSysExEvent(byte[] data) { /*...*/ }
    // ...
}
```
