To effectively manage note events DryWetMIDI provides the `NotesManager` class to help with this. Instead of messing with Note On/Off events this manager allows to operate by `Note` objects.

```csharp
using (var notesManager = new NotesManager(trackChunk.Events))
{
    NotesCollection notes = notesManager.Notes;

    var cSharpNotes = notes.Where(n => n.NoteName == NoteName.CSharp);
    notes.Add(new Note(NoteName.A, 4)
              {
                  Time = 123,
                  Length = 456,
                  Velocity = (SevenBitNumber)45
              });
}
```

`Note` has following public members:

```csharp
public sealed class Note : ILengthedObject
{
    // ...
    public Note(NoteName noteName, int octave) { /*...*/ }
    public Note(NoteName noteName, int octave, long length) { /*...*/ }
    public Note(NoteName noteName, int octave, long length, long time) { /*...*/ }
    public Note(SevenBitNumber noteNumber) { /*...*/ }
    public Note(SevenBitNumber noteNumber, long length) { /*...*/ }
    public Note(SevenBitNumber noteNumber, long length, long time) { /*...*/ }
    // ...
    public long Time { get; set; }
    public long Length { get; set; }
    public SevenBitNumber NoteNumber { get; set; }
    public SevenBitNumber Velocity { get; set; }
    public SevenBitNumber OffVelocity { get; set; }
    public FourBitNumber Channel { get; set; }
    public NoteName NoteName { get; }
    public int Octave { get; }
    // ...
}
```

Please read [general information about events managers](https://github.com/melanchall/drywetmidi/wiki/Events-managers) prior to use `NotesManager`.

To get collection of all notes being managed by the current `NotesManager` you need to use `Notes` property which returns `NotesCollection`. `NotesCollection` has methods for adding and removing notes and also can be enumerated since it implements `IEnumerable<Note>`. In addition to these methods there are extension ones contained in `TimedObjectUtilities` and `LenghthedObjectUtilities`. For example, you can get all notes in the first track chunk of a MIDI file that end at 20 seconds from the start of the file and get length of the first found note in hours:minutes:seconds format:

```csharp
TempoMap tempoMap = midiFile.GetTempoMap();

using (var notesManager = midiFile.GetTrackChunks().First().ManageNotes())
{
    var notesEndedAt20Seconds = notesManager.Notes
                                            .EndAtTime(new MetricTime(0, 0, 20),
                                                       tempoMap);

    var firstNoteLength = notesEndedAt20Seconds.First()
                                               .LengthAs<MetricLength>(tempoMap);
}
```

Read the [Time](https://github.com/melanchall/drywetmidi/wiki/Time) and [Length](https://github.com/melanchall/drywetmidi/wiki/Length) pages to learn more about custom time and length objects.

As you can see there is another way to get an instance of the `NotesManager` – through the `ManageNotes` extension method. This method and another useful ones are placed in `NotesManagingUtilities`. For example, to get all notes contained in a MIDI file you can write:

```csharp
IEnumerable<Note> notes = midiFile.GetNotes();
```