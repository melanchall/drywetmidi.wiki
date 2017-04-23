MIDI files are made up of *chunks*. Each chunk has a 4-character ID and a 32-bit length, which is the
number of bytes in the chunk. This structure allows future or custom chunk types to be designed which may be easily be
ignored if encountered by a program written before the chunk type is introduced or if the program doesn't know about the type.

DryMIDI allows you to implement custom chunks and write them to a MIDI file and then read them from the file. You don't need to read and write chunk's ID and length, you need take care about chunk's content only.

For example, we want to design a chunk that will contain information about changes in a MIDI file. A change is described by date and comment. Let's create the class to store single change.

```csharp
public sealed class Change
{
    public Change(DateTime date, string comment)
    {
        Date = date;
        Comment = comment;
    }

    public DateTime Date { get; }

    public string Comment { get; }
}
```

Now we are going to implement a custom chunk. Custom chunk class must be derived from the ```Chunk``` and must implement three abstract protected methods:

* ```ReadContent```;
* ```WriteContent```;
* ```GetContentSize```.

Also constructor of the class must call constructor of the base class (```Chunk```) passing chunk's ID to it. ID is a 4-character string. ID of our chunk will be *Hstr*. The class will look like this:

```csharp
public sealed class HistoryChunk : Chunk
{
    private const string Id = "Hstr";

    private readonly List<Change> _changes = new List<Change>();

    public HistoryChunk()
        : base(Id)
    {
    }

    public void AddChange(DateTime dateTime, string comment)
    {
        _changes.Add(new Change(dateTime, comment));
    }

    protected override void ReadContent(MidiReader reader, ReadingSettings settings, uint size)
    {
        throw new NotImplementedException();
    }

    protected override void WriteContent(MidiWriter writer, WritingSettings settings)
    {
        throw new NotImplementedException();
    }

    protected override uint GetContentSize(WritingSettings settings)
    {
        throw new NotImplementedException();
    }
}
```

Before we will start to implement three methods mentioned above we need to determine the format in which changes have to be read and be written. Chunk's content will be started with a count of changes represented by [variable-length quantity](https://en.wikipedia.org/wiki/Variable-length_quantity) (VLQ) number. The count followed by changes. Each change is represented by:

* one byte for day;
* one byte for month;
* two bytes for year;
* VLQ number for size of bytes array representing comment;
* bytes which represent comment.

To store comments we will use ```Encoding.Unicode```.

Let's implement the ```ReadContent``` method:

```csharp
protected override void ReadContent(MidiReader reader, ReadingSettings settings, uint size)
{
    var changesCount = reader.ReadVlqNumber();

    for (int i = 0; i < changesCount; i++)
    {
        var day = reader.ReadByte();
        var month = reader.ReadByte();
        var year = reader.ReadWord(); // two byte unsigned integer

        var commentLength = reader.ReadVlqNumber();
        var commentBytes = reader.ReadBytes(commentLength);
        var comment = Encoding.Unicode.GetString(commentBytes);

        AddChange(new DateTime(year, month, day), comment);
    }
}
```