Meta events represent non-MIDI data useful for the MIDI format. MIDI file can contain following meta events:

* [Channel Prefix](#channel-prefix)
* [End of Track](#end-of-track)
* [Key Signature](#key-signature)
* [Port Prefix](#port-prefix)
* [Sequence Number](#sequence-number)
* [Sequencer Specific](#sequencer-specific)
* [Set Tempo](#set-tempo)
* [SMPTE Offset](#smpte-offset)
* [Time Signature](#time-signature)
* [Copyright Notice](#copyright-notice)
* [Cue Point](#cue-point)
* [Device Name](#device-name)
* [Instrument Name](#instrument-name)
* [Lyric](#lyric)
* [Marker](#marker)
* [Program Name](#program-name)
* [Sequence/Track Name](#sequencetrack-name)
* [Text](#text)
* [Unknown](#unknown)

The class diagram below shows meta event types in the DryWetMIDI:

![Meta events class diagram](https://github.com/melanchall/drywetmidi/blob/develop/DryWetMidi/ClassDiagrams/MetaEventsClassDiagram.png)

```MetaEvent``` is the base class which represents meta event.

```csharp
public abstract class MetaEvent : MidiEvent
{
    // ...
    protected abstract void ReadContent(MidiReader reader, ReadingSettings settings, int size);

    protected abstract void WriteContent(MidiWriter writer, WritingSettings settings);

    protected abstract int GetContentSize();
    // ...
}
```

This class has three protected abstract methods which must be implemented by any non-abstract class derived from ```MetaEvent```. These methods need to be correctly implemented when you create your custom meta events. Visit [Custom meta events](https://github.com/melanchall/drywetmidi/wiki/Custom-meta-events) page to learn more.

Let's see on all meta event classes presented in the DryWetMIDI.

### Channel Prefix

```csharp
public sealed class ChannelPrefixEvent : MetaEvent
{
    // ...
    public ChannelPrefixEvent() { /*...*/ }
    // ...
    public ChannelPrefixEvent(byte channel) { /*...*/ }
    // ...

    public byte Channel { get; set; }
    // ...
}
```

### End of Track

```EndOfTrackEvent``` class is internal and cannot be created by user of the DryWetMIDI.

### Key Signature

```csharp
public sealed class KeySignatureEvent : MetaEvent
{
    // ...
    public const sbyte DefaultKey = 0;
    public const byte DefaultScale = 0;
    // ...

    public KeySignatureEvent() { /*...*/ }
    // ...
    public KeySignatureEvent(sbyte key, byte scale) { /*...*/ }
    // ...

    public sbyte Key { get; set; }
    // ...
    public byte Scale { get; set; }
    // ...
}
```

### Port Prefix

```csharp
public sealed class PortPrefixEvent : MetaEvent
{
    // ...
    public PortPrefixEvent() { /*...*/ }
    // ...
    public PortPrefixEvent(byte port) { /*...*/ }
    // ...

    public byte Port { get; set; }
    // ...
}
```

### Sequence Number

```csharp
public sealed class SequenceNumberEvent : MetaEvent
{
    // ...
    public SequenceNumberEvent() { /*...*/ }
    // ...
    public SequenceNumberEvent(short number) { /*...*/ }
    // ...

    public short Number { get; set; }
    // ...
}
```

### Sequencer Specific

```csharp
public sealed class SequencerSpecificEvent : MetaEvent
{
    // ...
    public SequencerSpecificEvent() { /*...*/ }
    // ...
    public SequencerSpecificEvent(byte[] data) { /*...*/ }
    // ...

    public byte[] Data { get; set; }
    // ...
}
```

### Set Tempo

```csharp
public sealed class SetTempoEvent : MetaEvent
{
    // ...
    public const long DefaultTempo = 500000;
    // ...

    public SetTempoEvent() { /*...*/ }
    // ...
    public SetTempoEvent(long microsecondsPerBeat) { /*...*/ }
    // ...

    public long MicrosecondsPerBeat { get; set; }
    // ...
}
```

### SMPTE Offset

```csharp

```

### Time Signature

```csharp

```

### Copyright Notice

```csharp

```

### Cue Point

```csharp

```

### Device Name

```csharp

```

### Instrument Name

```csharp

```

### Lyric

```csharp

```

### Marker

```csharp

```

### Program Name

```csharp

```

### Sequence/Track Name

```csharp

```

### Text

```csharp

```

### Unknown

```csharp

```