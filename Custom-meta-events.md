Meta events specify non-MIDI information useful to this format or to sequencers. As with chunks, future or custom meta events may be designed. Format of meta events allows to programs which don't know about these new events to skip them. DryWetMIDI allows you to implement custom meta events which can be written to a MIDI file track chunk and be read from it.

For example we want to create an event which will hold an image. Custom meta event must be derived from the ```MetaEvent``` and must implement four abstract protected methods:

* ```ReadContentData```;
* ```WriteContentData```;
* ```GetContentDataSize```;
* ```CloneEvent```.

Also the class must have parameterless constructor.

```csharp
public sealed class ImageEvent : MetaEvent
{
    public ImageEvent()
    {
    }

    public ImageEvent(Image image)
    {
        Image = image;
    }

    public Image Image { get; set; }

    protected override void ReadContentData(MidiReader reader, ReadingSettings settings, int size)
    {
        throw new NotImplementedException();
    }

    protected override void WriteContentData(MidiWriter writer, WritingSettings settings)
    {
        throw new NotImplementedException();
    }

    protected override int GetContentDataSize()
    {
        throw new NotImplementedException();
    }

    protected override MidiEvent CloneEvent()
    {
        throw new NotImplementedException();
    }
}
```

Now we implement methods mentioned above. Start from the ```ReadContentData```:

```csharp
protected override void ReadContentData(MidiReader reader, ReadingSettings settings, int size)
{
    if (size == 0)
        return;

    var imageBytes = reader.ReadBytes(size);

    var converter = new ImageConverter();
    Image = (Image)converter.ConvertFrom(imageBytes);
}
```

Every meta event contains size of the event's content. Size is passed to ```ReadContentData``` through *size* parameter so we know how much bytes we need to read in order to restore an image.

```ReadingSettings``` is not a sealed class so you can derive from it and pass your custom settings through *settings* parameter and then do some special actions while reading the event's content.

Now let's implement ```WriteContentData```:

```csharp
protected override void WriteContentData(MidiWriter writer, WritingSettings settings)
{
    if (Image == null)
        return;

    var converter = new ImageConverter();
    var imageBytes = (byte[])converter.ConvertTo(Image, typeof(byte[]));

    writer.WriteBytes(imageBytes);
}
```

```WritingSettings``` is not a sealed class so you can derive from it and pass your custom settings through *settings* parameter and then do some special actions while writing the event's content.

Now we have to implement ```GetContentDataSize```:

```csharp
protected override int GetContentDataSize()
{
    if (Image == null)
        return 0;

    var converter = new ImageConverter();
    var imageBytes = (byte[])converter.ConvertTo(Image, typeof(byte[]));

    return imageBytes.Length;
}
```

Value returned by this method will be written to the event as its content size.

All events implement [ICloneable](https://msdn.microsoft.com/library/system.icloneable(v=vs.110).aspx) interface so we need to write some code to support it:

```csharp
protected override MidiEvent CloneEvent()
{
    return new ImageEvent(Image?.Clone() as Image);
}
```

Custom meta event is completely implemented. In order to read and write it we must assign status byte to the event. You have to pick value from the [0x5F; 0x7E] range which will be the status byte of your event type. See code sample below to know how to read and write custom meta event:

```csharp
// Define collection of custom meta event types along with
// corresponding status bytes.

var customMetaEventTypes = new EventTypesCollection
                           {
                               { typeof(ImageEvent), 0x5F }
                           };

// Write an image event to an existing file.

var file = MidiFile.Read("My Great Song.mid");

var trackChunk = file.Chunks.OfType<TrackChunk>().First();

var image = Image.FromFile("My image.jpg");
var imageEvent = new ImageEvent(image);
trackChunk.Events.Add(imageEvent);

file.Write("My Great Song.mid",
           true,
           MidiFileFormat.MultiTrack,
           new WritingSettings
           {
               CustomMetaEventTypes = customMetaEventTypes
           });

// Read a MIDI file with ImageEvent inside.
//
// Note that if you don't specify custom meta event through CustomMetaEventTypes
// property of the ReadingSettings it will be read as UnknownMetaEvent.

var updatedFile = MidiFile.Read("My Great Song.mid",
                                new ReadingSettings
                                {
                                    CustomMetaEventTypes = customMetaEventTypes
                                });
```