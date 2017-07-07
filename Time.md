All times are presented in a MIDI file as some integer values meaning of which is defined by the time division of the file. In practice it can be more useful to operate by time expressed in more understandable format such as hours, minutes and seconds. DryWetMIDI provides following time classes:

* [MetricTime](#metrictime) for hours, minutes, seconds;
* [MusicalTime](#musicaltime) for bars, beats, ticks.

Also there is the `TimeConverter` class that allows to convert time from one representation to another. Note that these conversions require tempo map of a MIDI file.

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

long midiTime = TimeConverter.ConvertFrom(new MetricTime(0, 1, 20), tempoMap);
MetricTime metricTime = TimeConverter.ConvertTo<MetricTime>(midiTime, tempoMap);
MusicalTime musicalTime = TimeConverter.ConvertTo<MusicalTime>(metricTime, tempoMap);
```

Also there are extension methods for objects that implement `ITimedObject` interface. These methods placed in `TimedObjectUtilities` and can take custom time objects as an argument. For example, you can get `Time` of a `TimedEvent` as an instance of the `MusicalTime`:

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

TimedEvent firstTimedEvent = midiFile.GetTimedEvents().First();
var time = firstTimedEvent.TimeAs<MusicalTime>(tempoMap);
```

Knowing that you can easily calculate duration of a MIDI file:

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();
TimeSpan midiFileDuration = midiFile.GetTimedEvents()
                                    .LastOrDefault(e => e.Event is NoteOffEvent)
                                    ?.TimeAs<MetricTime>(tempoMap)
                                    ?.ToTimeSpan() ?? new TimeSpan();
```

## MetricTime

`MetricTime` represents time in hours, minutes, seconds and has following public members:

```csharp
public sealed class MetricTime : ITime
{
    // ...
    public MetricTime(long totalMicroseconds) { /*...*/ }
    public MetricTime(TimeSpan timeSpan) { /*...*/ }
    public MetricTime(int hours, int minutes, int seconds) { /*...*/ }
    public MetricTime(int hours, int minutes, int seconds, int milliseconds) { /*...*/ }
    // ...
    public long TotalMicroseconds { get; }
    public int Hours { get; }
    public int Minutes { get; }
    public int Seconds { get; }
    public int Milliseconds { get; }
    // ...
    public TimeSpan ToTimeSpan() { /*...*/ }
    public string ToString(string format, IFormatProvider formatProvider) { /*...*/ }
    public string ToString(string format) { /*...*/ }
    // ...
    public static MetricTime operator +(MetricTime time1, MetricTime time2) { /*...*/ }
    public static MetricTime operator -(MetricTime time1, MetricTime time2) { /*...*/ }
    public static bool operator <(MetricTime time1, MetricTime time2) { /*...*/ }
    public static bool operator >(MetricTime time1, MetricTime time2) { /*...*/ }
    public static bool operator <=(MetricTime time1, MetricTime time2) { /*...*/ }
    public static bool operator >=(MetricTime time1, MetricTime time2) { /*...*/ }
    // ...
}
```

## MusicalTime

`MusicalTime` represents time in bars, beats, ticks and has following public members:

```csharp
public sealed class MusicalTime : ITime
{
    // ...
    public MusicalTime(int bars, int beats, int ticks, int beatLength) { /*...*/ }
    // ...
    public int Bars { get; }
    public int Beats { get; }
    public int Ticks { get; }
    public int BeatLength { get; }
    // ...
    public static MusicalTime operator +(MusicalTime time1, MusicalTime time2) { /*...*/ }
    public static MusicalTime operator -(MusicalTime time1, MusicalTime time2) { /*...*/ }
    public static bool operator <(MusicalTime time1, MusicalTime time2) { /*...*/ }
    public static bool operator >(MusicalTime time1, MusicalTime time2) { /*...*/ }
    public static bool operator <=(MusicalTime time1, MusicalTime time2) { /*...*/ }
    public static bool operator >=(MusicalTime time1, MusicalTime time2) { /*...*/ }
    // ...
}
```