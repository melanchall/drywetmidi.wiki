Length of an object is presented in a MIDI file as some integer values meaning of which is defined by the time division of the file. In practice it can be more useful to operate by length expressed in more understandable format such as hours, minutes and seconds. DryWetMIDI provides following length classes:

* [MetricLength](#metriclength) for hours, minutes, seconds.

Also there is the `LengthConverter` class that allows to convert length from one representation to another. Note that these conversions require tempo map of a MIDI file.

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

long midiLength = LengthConverter.ConvertFrom(new MetricLength(0, 1, 20), tempoMap);
MetricLength metricLength = LengthConverter.ConvertTo<MetricLength>(midiLength, tempoMap);
```

Also there are extension methods for objects that implement `ILengthedObject` interface. These methods placed in `LengthedObjectUtilities` and can take custom length objects as an argument. For example, you can get `Length` of a `Note` as an instance of the `MetricLength`:

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

Note firstNote = midiFile.GetNotes().First();
var length = firstNote.LengthAs<MetricLength>(tempoMap);
```

## MetricLength

`MetricLength` represents length in hours, minutes, seconds and has following public members:

```csharp

```