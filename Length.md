Length of an object is presented in a MIDI file as some integer values meaning of which is defined by the time division of the file. In practice it can be more useful to operate by length expressed in more understandable format such as hours, minutes and seconds. DryWetMIDI provides following length classes:

* [MetricLength](#metriclength) for hours, minutes, seconds;
* [MusicalLength](#musicallength) for a fraction of the whole note's length;
* [MathLength](#mathlength) for a simple mathematical operation on two `ILength` objects: summation or subtraction.

Also there is the `LengthConverter` class that allows to convert length from one representation to another. Note that these conversions require [tempo map](https://github.com/melanchall/drywetmidi/wiki/Tempo-map) of a MIDI file.

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

long midiLength = LengthConverter.ConvertFrom(new MetricLength(0, 1, 20), 0, tempoMap);
MetricLength metricLength = LengthConverter.ConvertTo<MetricLength>(midiLength, 0, tempoMap);
MusicalLength musicalLength = LengthConverter.ConvertTo<MusicalLength>(metricLength, 0, tempoMap);
```

Also there are extension methods for objects that implement `ILengthedObject` interface. These methods placed in `LengthedObjectUtilities` and can take custom length objects as an argument. For example, you can get `Length` of a `Note` as an instance of the `MetricLength`:

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

Note firstNote = midiFile.GetNotes().First();
var length = firstNote.LengthAs<MetricLength>(tempoMap);
```

Or you can set note's length to length of two triplet eighth notes:

```csharp
note.Length = LengthConverter.ConvertFrom(new MusicalLength(2 * MusicalFraction.EighthTriplet),
                                          note.Time,
                                          tempoMap);
```

## MetricLength

`MetricLength` represents length in hours, minutes, seconds and has following public members:

```csharp
public sealed class MetricLength : ILength, IFormattable
{
    // ...
    public MetricLength() { /*...*/ }
    public MetricLength(long totalMicroseconds) { /*...*/ }
    public MetricLength(MetricTime time) { /*...*/ }
    public MetricLength(int hours, int minutes, int seconds) { /*...*/ }
    public MetricLength(int hours, int minutes, int seconds, int milliseconds) { /*...*/ }
    // ...
    public long TotalMicroseconds { get; }
    public int Hours { get; }
    public int Minutes { get; }
    public int Seconds { get; }
    public int Milliseconds { get; }
    // ...
    public string ToString(string format, IFormatProvider formatProvider) { /*...*/ }
    public string ToString(string format) { /*...*/ }
    // ...
    public static implicit operator MetricLength(TimeSpan timeSpan) { /*...*/ }
    public static implicit operator TimeSpan(MetricLength length) { /*...*/ }
    // ...
    public static bool operator ==(MetricLength length1, MetricLength length2) { /*...*/ }
    public static bool operator !=(MetricLength length1, MetricLength length2) { /*...*/ }
    public static MetricLength operator +(MetricLength length1, MetricLength length2) { /*...*/ }
    public static MetricLength operator -(MetricLength length1, MetricLength length2) { /*...*/ }
    public static bool operator <(MetricLength length1, MetricLength length2) { /*...*/ }
    public static bool operator >(MetricLength length1, MetricLength length2) { /*...*/ }
    public static bool operator <=(MetricLength length1, MetricLength length2) { /*...*/ }
    public static bool operator >=(MetricLength length1, MetricLength length2) { /*...*/ }
    // ...
}
```

## MusicalLength

`MusicalLength` represents length in a fraction of the whole note's length and has following public members:

```csharp
public sealed class MusicalLength : ILength
{
    // ...
    public MusicalLength(Fraction fraction) { /*...*/ }
    // ...
    public Fraction Fraction { get; }
    // ...
    public static implicit operator MusicalLength(Fraction fraction) { /*...*/ }
    public static implicit operator Fraction(MusicalLength length) { /*...*/ }
    // ...
    public static bool operator ==(MusicalLength length1, MusicalLength length2) { /*...*/ }
    public static bool operator !=(MusicalLength length1, MusicalLength length2) { /*...*/ }
    public static MusicalLength operator +(MusicalLength length1, MusicalLength length2) { /*...*/ }
    public static MusicalLength operator -(MusicalLength length1, MusicalLength length2) { /*...*/ }
    public static bool operator <(MusicalLength length1, MusicalLength length2) { /*...*/ }
    public static bool operator >(MusicalLength length1, MusicalLength length2) { /*...*/ }
    public static bool operator <=(MusicalLength length1, MusicalLength length2) { /*...*/ }
    public static bool operator >=(MusicalLength length1, MusicalLength length2) { /*...*/ }
    // ...
}
```

## MathLength

Represents a simple mathematical operation on length (addition or subtraction of an arbitrary length) and has following public members:

```csharp
public sealed class MathLength : ILength
{
    // ...
    public MathLength(ILength length1, ILength length2, MathOperation operation = MathOperation.Sum) { /*...*/ }
    // ...
    public ILength Length1 { get; }
    public ILength Length2 { get; }
    public MathOperation Operation { get; }
    // ...
}
```