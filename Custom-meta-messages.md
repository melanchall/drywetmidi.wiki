Meta messages specify non-MIDI information useful to this format or to sequencers. As with chunks, future or custom meta messages may be designed. Format of meta messages allows to programs which don't know about these new messages to skip them. DryMIDI allows you to implement custom meta messages which can be written to a MIDI file track chunk and be read from it.

For example we want to create message which will hold an image. Custom meta message must be derived from the ```MetaMessage``` and must implement four abstract protected methods:

* ```ReadContentData```;
* ```WriteContentData```;
* ```GetContentDataSize```;
* ```CloneMessage```.

Also the class must have parameterless constructor.

```csharp
public sealed class ImageMessage : MetaMessage
{
    public ImageMessage()
    {
    }

    public ImageMessage(Image image)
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

    protected override Message CloneMessage()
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

Every meta message contains size of the message's content. Size is passed to ```ReadContentData``` through *size* parameter so we know how much bytes we need to read in order to restore an image.

```ReadingSettings``` is not a sealed class so you can derive from it and pass your custom settings through *settings* parameter and then do some special actions while reading the message's content.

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

```WritingSettings``` is not a sealed class so you can derive from it and pass your custom settings through *settings* parameter and then do some special actions while writing the message's content.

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

Value returned by this method will be written to the message as its content size.

All messages implement ```ICloneable``` interface so we need to write some code to support it:

```csharp
protected override Message CloneMessage()
{
    return new ImageMessage(Image?.Clone() as Image);
}
```

Custom meta message is completely implemented. In order to read and write it we must assign status byte to the message. You have to pick value from the [0x5F; 0x7E] range which will be the status byte of your message type. See code sample below to know how to read and write custom meta message:

```csharp
// Write an image to an existing file.

var file = MidiFile.Read("My Great Song.mid");

var trackChunk = file.Chunks.OfType<TrackChunk>().First();

var image = Image.FromFile("My image.jpg");
var message = new ImageMessage(image);
trackChunk.Messages.Add(message);

file.Write("My Great Song.mid",
           true,
           MidiFileFormat.MultiTrack,
           new WritingSettings
           {
               CustomMetaMessageTypes = new MessageTypesCollection
                                        {
                                            { typeof(ImageMessage), 0x5F }
                                        }
           });

// Read a MIDI file with ImageMessage inside.
//
// Note that if you don't specify custom meta message through CustomMetaMessageTypes
// property of the ReadingSettings it will be read as UnknownMetaMessage.

var updatedFile = MidiFile.Read("My Great Song.mid",
                                new ReadingSettings
                                {
                                    CustomMetaMessageTypes = new MessageTypesCollection
                                                             {
                                                                 { typeof(ImageMessage), 0x5F }
                                                             }
                                });
```