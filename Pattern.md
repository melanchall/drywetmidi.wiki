DryWetMIDI provides a way to create a MIDI file in more "musical" manner. The key class here is the `PatternBuilder` which allows to build a musical composition. `PatternBuilder` provides a fluent interface to program the music. For example, you can insert a note like this:

```csharp
var patternBuilder = new PatternBuilder()

    // Insert the A4 note with length of 5/17 and velocity of 68

    .Note(OctaveDefinition.Get(4).A,
          new MusicalLength(new Fraction(5, 17)),
          (SevenBitNumber)68)

    // Insert the G#3 note with default length and velocity

    .Note(OctaveDefinition.Get(3).GSharp);
```

In the example above the last `Note` method inserts a note with default length and velocity that can be set via corresponding methods at any moment:

```csharp
var patternBuilder = new PatternBuilder()

    // Set default note length and velocity

    .SetNoteLength((MusicalLength)MusicalFraction.Half)
    .SetVelocity((SevenBitNumber)50)

    // All the following notes will have half length and velocity of 50

    .Note(OctaveDefinition.Get(4).A)
    .Note(NoteDefinition.Get(NoteName.B, 1))
    .Note(-IntervalDefinition.Two)

    .SetNoteLength((MusicalLength)MusicalFraction.Quarter)

    // All the following notes will have quarter length

    .Note(OctaveDefinition.Get(2).A);
```

`.Note(-IntervalDefinition.Two)` inserts a note that has the pitch of two half steps down of a root note. The default root note is C4 but you can set it to another one:

```csharp
var patternBuilder = new PatternBuilder()
    .SetRootNote(NoteDefinition.Get(NoteName.A, 2))

    // All the following intervals will be calculated relative to the A2

    .Note(IntervalDefinition.One)          // A2 + 1  (A#2)
    .Note(IntervalDefinition.Four)         // A2 + 4  (C#3)
    .Note(-IntervalDefinition.One)         // A2 - 1  (G#2)
    .Note(-IntervalDefinition.Twelve * 2)  // A2 - 24 (A0);
```