DryWetMIDI provides a way to create a MIDI file in more "musical" manner. The key class here is the `PatternBuilder` which allows to build a musical composition. `PatternBuilder` provides a fluent interface to program the music. For example, you can insert a note:

```csharp
var patternBuilder = new PatternBuilder()
    .Note(OctaveDefinition.Get(4).A,
          new MusicalLength(new Fraction(5, 17)),
          (SevenBitNumber)68)
    .Note(OctaveDefinition.Get(3).GSharp);
```