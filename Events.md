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

## ChannelEvent

```csharp
public abstract class ChannelEvent : MidiEvent
{
    // ...
    public FourBitNumber Channel { get; set; }
    // ...
}
```

### ChannelAftertouchEvent

```csharp
public sealed class ChannelAftertouchEvent : ChannelEvent
{
    // ...
    public ChannelAftertouchEvent() { /*...*/ }
    // ...
    public ChannelAftertouchEvent(SevenBitNumber aftertouchValue) { /*...*/ }
    // ...

    public SevenBitNumber AftertouchValue { get; set; }
    // ...
}
```

### ControlChangeEvent

```csharp
public sealed class ControlChangeEvent : ChannelEvent
{
    // ...
    public ControlChangeEvent() { /*...*/ }
    public ControlChangeEvent(SevenBitNumber controlNumber, SevenBitNumber controlValue) { /*...*/ }
    // ...

    public SevenBitNumber ControlNumber { get; set; }
    // ...
    public SevenBitNumber ControlValue { get; set; }
    // ...
}
```

### NoteAftertouchEvent

```csharp
public sealed class NoteAftertouchEvent : ChannelEvent
{
    // ...
    public NoteAftertouchEvent() { /*...*/ }
    // ...
    public NoteAftertouchEvent(SevenBitNumber noteNumber, SevenBitNumber aftertouchValue) { /*...*/ }
    // ...

    public SevenBitNumber NoteNumber { get; set; }
    // ...
    public SevenBitNumber AftertouchValue { get; set; }
    // ...
}
```

### NoteOffEvent

```csharp
public sealed class NoteOffEvent : ChannelEvent
{
    // ...
    public NoteOffEvent() { /*...*/ }
    // ...
    public NoteOffEvent(SevenBitNumber noteNumber, SevenBitNumber velocity) { /*...*/ }
    // ...

    public SevenBitNumber NoteNumber { get; set; }
    // ...
    public SevenBitNumber Velocity { get; set; }
    // ...
}
```

### NoteOnEvent

```csharp
public sealed class NoteOnEvent : ChannelEvent
{
    // ...
    public NoteOnEvent() { /*...*/ }
    // ...
    public NoteOnEvent(SevenBitNumber noteNumber, SevenBitNumber velocity) { /*...*/ }
    // ...

    public SevenBitNumber NoteNumber { get; set; }
    // ...
    public SevenBitNumber Velocity { get; set; }
    // ...
}
```

### PitchBendEvent

```csharp
public sealed class PitchBendEvent : ChannelEvent
{
    // ...
    public PitchBendEvent() { /*...*/ }
    // ...
    public PitchBendEvent(ushort pitchValue) { /*...*/ }
    // ...

    public ushort PitchValue { get; set; }
    // ...
}
```

### ProgramChangeEvent

```csharp
public sealed class ProgramChangeEvent : ChannelEvent
{
    // ...
    public ProgramChangeEvent() { /*...*/ }
    // ...
    public ProgramChangeEvent(SevenBitNumber programNumber) { /*...*/ }
    // ...

    public SevenBitNumber ProgramNumber { get; set; }
    // ...
}
```