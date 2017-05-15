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
* [Sequence/Track Name](#sequence-track-name)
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

### End of Track

### Key Signature

### Port Prefix

### Sequence Number

### Sequencer Specific

### Set Tempo

### SMPTE Offset

### Time Signature

### Copyright Notice

### Cue Point

### Device Name

### Instrument Name

### Lyric

### Marker

### Program Name

### Sequence/Track Name

### Text

### Unknown