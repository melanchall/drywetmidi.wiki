All times and lengths in a MIDI file are presented as some long values in units defined by the time division of a file. In practice it is much more convenient to operate by "human understandable" representations like seconds or bars/beats. In fact there is no difference between time and length since time within a MIDI file is just a length that always starts at zero. The _time span_ term will be used to describe both time and length. DryWetMIDI provides the following classes to represent time span:

* [MetricTimeSpan](#metrictimespan) for time span in terms of microseconds;
* [BarBeatTimeSpan](#barbeattimespan) for time span in terms of number of bars, beats and ticks;
* [MusicalTimeSpan](#musicaltimespan) for time span in terms of a fraction of the whole note length;
* [MidiTimeSpan](#miditimespan) exists for unification purposes and simply holds long value in units defined by the time division of a file.

All time span classes implement `ITimeSpan` interface that has following public members:

```csharp
public interface ITimeSpan
{
    ITimeSpan Add(ITimeSpan timeSpan, TimeSpanMode mode);
    ITimeSpan Subtract(ITimeSpan timeSpan, TimeSpanMode mode);
    ITimeSpan Multiply(double multiplier);
    ITimeSpan Divide(double divisor);
    ITimeSpan Clone();
}
```

To convert time span between different representations you should use `TimeConverter` or `LengthConverter` classes (these conversions require [[tempo map|Tempo-map]] of a MIDI file):

```csharp
// Tempo map is needed in order to perform time span conversions

TempoMap tempoMap = midiFile.GetTempoMap();

// =================================================================================================
// Time conversion
// -------------------------------------------------------------------------------------------------
// You can use LengthConverter as well but with the TimeConverter you don't need to specify time
// where time span starts since it is always zero.
// =================================================================================================

// Some time in MIDI ticks (we assume time division of a MIDI file is "ticks per quarter note")

long ticks = 123;

// Convert ticks to metric time

MetricTimeSpan metricTime = TimeConverter.ConvertTo<MetricTimeSpan>(ticks, tempoMap);

// Convert ticks to musical time

MusicalTimeSpan musicalTimeFromTicks = TimeConverter.ConvertTo<MusicalTimeSpan>(ticks, tempoMap);

// Convert metric time to musical time

MusicalTimeSpan musicalTimeFromMetric = TimeConverter.ConvertTo<MusicalTimeSpan>(metricTime, tempoMap);

// Convert metric time to bar/beat time

BarBeatTimeSpan barBeatTimeFromMetric = TimeConverter.ConvertTo<BarBeatTimeSpan>(metricTime, tempoMap);

// Convert musical time back to ticks

long ticksFromMusical = TimeConverter.ConvertFrom(musicalTimeFromTicks, tempoMap);

// =================================================================================================
// Length conversion
// -------------------------------------------------------------------------------------------------
// Length conversion is the same as time conversion but you need to specify the time where
// a time span starts.
// =================================================================================================

// Convert ticks to metric length

MetricTimeSpan metricLength = LengthConverter.ConvertTo<MetricTimeSpan>(ticks, time, tempoMap);

// Convert metric length to musical length using metric time

MusicalTimeSpan musicalLengthFromMetric = LengthConverter.ConvertTo<MusicalTimeSpan>(metricLength,
                                                                                     metricTime,
                                                                                     tempoMap);

// Convert musical length back to ticks

long ticksFromMetricLength = LengthConverter.ConvertFrom(metricLength, time, tempoMap);
```

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

long midiTime = TimeConverter.ConvertFrom(new MetricTimeSpan(0, 1, 20), tempoMap);
MetricTimeSpan metricTime = TimeConverter.ConvertTo<MetricTimeSpan>(midiTime, tempoMap);
MusicalTimeSpan musicalTime = TimeConverter.ConvertTo<MusicalTimeSpan>(metricTime, tempoMap);
```

You could notice that `LengthConverter`'s methods take a time. In general case MIDI file has changes of the tempo and time signature. Thus the same long value can represent different amount of seconds, for example, depending on the time of an object with length of this value. The methods above can take time either as `long` or as `ITimeSpan`.

There are some useful methods in the `TimedObjectUtilities` class. This class contains extension methods for types that implement the `ITimedObject` interface – `TimedEvent`, `Note` and `Chord`. For example, you can get time of a timed event in hours, minutes, seconds with `TimeAs` method:

```csharp
var metricTime = timedEvent.TimeAs<MetricTimeSpan>(tempoMap);
```

Or you can find all notes of a MIDI file that start at time of 10 bars and 4 beats:

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();
IEnumerable<Note> notes = midiFile.GetNotes()
                                  .AtTime(new BarBeatTimeSpan(10, 4), tempoMap);
```

Also there is the `LengthedObjectUtilities` class. This class contains extension methods for types that implement the `ILengthedObject` interface – `Note` and `Chord`. For example, you can get length of a note as a fraction of the whole note with `LengthAs` method:

```csharp
var musicalLength = note.LengthAs<MusicalTimeSpan>(tempoMap);
```

Or you can get all notes of a MIDI file that end exactly at 30 seconds from the start of the file:

```csharp
var tempoMap = midiFile.GetTempoMap();
var notesAt30sec = midiFile.GetNotes()
                           .EndAtTime(new MetricTimeSpan(0, 0, 30), tempoMap);
```

If you want, for example, to know length of a MIDI file in minutes and seconds, you can use this code:

```csharp
var tempoMap = midiFile.GetTempoMap();
var midiFileDuration = midiFile.GetTimedEvents()
                               .LastOrDefault(e => e.Event is NoteOffEvent)
                              ?.TimeAs<MetricTimeSpan>(tempoMap)
                              ?? new MetricTimeSpan();
```

Both `TimeAs` and `LengthAs` methods have non-generic versions where the desired type of result should be passed as an argument of the `TimeSpanType` type. `TimeSpanType` enum has following values:

Value | Description
----- | -----------
`Metric` | Result will be of the `MetricTimeSpan` type.
`Musical` | Result will be of the `MusicalTimeSpan` type.
`BarBeat` | Result will be of the `BarBeatTimeSpan` type.
`Midi` | Result will be of the `MidiTimeSpan` type.

## MetricTimeSpan

`MetricTimeSpan` represents time span in hours, minutes, seconds and has following public members:

```csharp
public sealed class MetricTimeSpan : ITimeSpan
{
    // ...
    public MetricTimeSpan() { /*...*/ }
    public MetricTimeSpan(long totalMicroseconds) { /*...*/ }
    public MetricTimeSpan(TimeSpan timeSpan) { /*...*/ }
    public MetricTimeSpan(int hours, int minutes, int seconds) { /*...*/ }
    public MetricTimeSpan(int hours, int minutes, int seconds, int milliseconds) { /*...*/ }
    // ...
    public long TotalMicroseconds { get; }
    public int Hours { get; }
    public int Minutes { get; }
    public int Seconds { get; }
    public int Milliseconds { get; }
    // ...
    public static bool TryParse(string input, out MetricTimeSpan timeSpan) { /*...*/ }
    public static MetricTimeSpan Parse(string input) { /*...*/ }
    // ...
    public static implicit operator MetricTimeSpan(TimeSpan timeSpan) { /*...*/ }
    public static implicit operator TimeSpan(MetricTimeSpan timeSpan) { /*...*/ }
    // ...
    public static bool operator ==(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    public static bool operator !=(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    public static MetricTimeSpan operator +(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    public static MetricTimeSpan operator -(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <=(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >=(MetricTimeSpan timeSpan1, MetricTimeSpan timeSpan2) { /*...*/ }
    // ...
}
```

## BarBeatTimeSpan

`BarBeatTimeSpan` represents time span in terms of number of bars, beats and ticks and has following public members:

```csharp
public sealed class BarBeatTimeSpan : ITimeSpan
{
    // ...
    public BarBeatTimeSpan() { /*...*/ }
    public BarBeatTimeSpan(long bars, long beats) { /*...*/ }
    public BarBeatTimeSpan(long bars, long beats, long ticks) { /*...*/ }
    // ...
    public long Bars { get; }
    public long Beats { get; }
    public long Ticks { get; }
    // ...
    public static bool TryParse(string input, out BarBeatTimeSpan timeSpan) { /*...*/ }
    public static BarBeatTimeSpan Parse(string input) { /*...*/ }
    // ...
    public static bool operator ==(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    public static bool operator !=(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    public static BarBeatTimeSpan operator +(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    public static BarBeatTimeSpan operator -(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <=(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >=(BarBeatTimeSpan timeSpan1, BarBeatTimeSpan timeSpan2) { /*...*/ }
    // ...
}
```

## MusicalTimeSpan

`MusicalTimeSpan` represents time span as a fraction of the whole note and has following public members:

```csharp
public sealed class MusicalTimeSpan : ITimeSpan
{
    // ...
    public static readonly MusicalTimeSpan Whole;
    public static readonly MusicalTimeSpan Half;
    public static readonly MusicalTimeSpan Quarter;
    public static readonly MusicalTimeSpan Eighth;
    public static readonly MusicalTimeSpan Sixteenth;
    public static readonly MusicalTimeSpan ThirtySecond;
    public static readonly MusicalTimeSpan SixtyFourth;
    // ...
    public MusicalTimeSpan() { /*...*/ }
    public MusicalTimeSpan(long fraction) { /*...*/ }
    public MusicalTimeSpan(long numerator, long denominator) { /*...*/ }
    // ...
    public long Numerator { get; }
    public long Denominator { get; }
    // ...
    public MusicalTimeSpan Dotted(int dotsCount) { /*...*/ }
    public MusicalTimeSpan SingleDotted() { /*...*/ }
    public MusicalTimeSpan DoubleDotted() { /*...*/ }
    public MusicalTimeSpan Tuplet(int tupletNotesCount, int tupletSpaceSize) { /*...*/ }
    public MusicalTimeSpan Triplet() { /*...*/ }
    public MusicalTimeSpan Duplet() { /*...*/ }
    public static bool TryParse(string input, out MusicalTimeSpan timeSpan) { /*...*/ }
    public static MusicalTimeSpan Parse(string input) { /*...*/ }
    // ...
    public static bool operator ==(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    public static bool operator !=(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    public static MusicalTimeSpan operator *(MusicalTimeSpan timeSpan, long number) { /*...*/ }
    public static MusicalTimeSpan operator *(long number, MusicalTimeSpan timeSpan) { /*...*/ }
    public static MusicalTimeSpan operator /(MusicalTimeSpan timeSpan, long number) { /*...*/ }
    public static MusicalTimeSpan operator +(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    public static MusicalTimeSpan operator -(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <=(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >=(MusicalTimeSpan timeSpan1, MusicalTimeSpan timeSpan2) { /*...*/ }
    // ...
}
```

## MidiTimeSpan

`MidiTimeSpan` represents time span as amount of time measured in units defined by the time division of a MIDI file and has following public members:

```csharp
public sealed class MidiTimeSpan : ITimeSpan
{
    // ...
    public MidiTimeSpan() { /*...*/ }
    public MidiTimeSpan(long timeSpan) { /*...*/ }
    // ...
    public long TimeSpan { get; }
    // ...
    public static bool TryParse(string input, out MidiTimeSpan timeSpan) { /*...*/ }
    public static MidiTimeSpan Parse(string input) { /*...*/ }
    // ...
    public static explicit operator MidiTimeSpan(long timeSpan) { /*...*/ }
    public static implicit operator long(MidiTimeSpan timeSpan) { /*...*/ }
    // ...
    public static bool operator ==(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    public static bool operator !=(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    public static MidiTimeSpan operator +(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    public static MidiTimeSpan operator -(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    public static bool operator <=(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    public static bool operator >=(MidiTimeSpan timeSpan1, MidiTimeSpan timeSpan2) { /*...*/ }
    // ...
}
```

## Arithmetic operations

`ITimeSpan` interface has several methods to perform arithmetic operations on time spans. For example, to add metric length to metric time you can write:

```csharp
var timeSpan1 = new MetricTimeSpan(0, 2, 20);
var timeSpan2 = new MetricTimeSpan(0, 0, 10);
ITimeSpan result = timeSpan1.Add(timeSpan2, TimeSpanMode.TimeLength);
```

You need to specify mode of the operation. In the example above `TimeLength` is used which means that first time span represents a time and the second one represents a length. This information is needed for conversion engine when operands are of different types. There are also `TimeTime` and `LengthLength` modes.

You can also subtract one time span from another one:

```csharp
var timeSpan1 = new MetricTimeSpan(0, 10, 0);
var timeSpan2 = new MusicalTimeSpan(3, 8);
ITimeSpan result = timeSpan1.Subtract(timeSpan2, TimeSpanMode.TimeTime);
```

If operands of the same type, result time span will be of this type too. But if you sum or subtract time spans of different types, the type of a result time span will be `MathTimeSpan` which holds operands along with operation (addition or subtraction) and mode. `MathTimeSpan` has following public members:

```csharp
public sealed class MathTimeSpan : ITimeSpan
{
    // ...
    public ITimeSpan TimeSpan1 { get; }
    public ITimeSpan TimeSpan2 { get; }
    public MathOperation Operation { get; }
    public TimeSpanMode Mode { get; }
    // ...
}
```

To stretch or shrink a time span use `Multiply` or `Divide` methods:

```csharp
ITimeSpan stretchedTimeSpan = new MetricTimeSpan(0, 0, 10).Multiply(2.5);
ITimeSpan shrinkedTimeSpan = new BarBeatTimeSpan(0, 2).Divide(2);
```