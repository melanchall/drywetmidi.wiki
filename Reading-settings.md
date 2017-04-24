You can adjust process of reading a MIDI file with help of the ```ReadingSettings``` class. Create an instance of it, set some properties and pass the instance to the ```Load``` method of the ```MidiFile```. Members of the ```ReadingSettings``` are described below.

### UnexpectedTrackChunksCountPolicy

Gets or sets reaction of the reading engine on unexpected track chunks count. The default is ```UnexpectedTrackChunksCountPolicy.Ignore```. This policy will be taken into account if actual track chunks count is less or greater than tracks number specified in the file's header chunk. If ```UnexpectedTrackChunksCountPolicy.Abort``` is used an instance of the ```UnexpectedTrackChunksCountException``` will be thrown while loading the file if track chunks count is unexpected.

The type of this property is ```UnexpectedTrackChunksCountPolicy``` enum. Values are listed in the table below.

Value | Description
----- | -----------
Ignore | Ignore unexpected track chunks count.
Abort | Abort reading and throw an ```UnexpectedTrackChunksCountException```.

### ExtraTrackChunkPolicy

Gets or sets reaction of the reading engine on new track chunk if already read track chunks count is greater or equals the one declared in the file's header chunk. The default is ```ExtraTrackChunkPolicy.Read```.

The type of this property is ```ExtraTrackChunkPolicy``` enum. Values are listed in the table below.

Value | Description
----- | -----------
Read | Read the track chunk anyway.
Skip | Skip the chunk and go to the next one.

### UnknownChunkIdPolicy

Gets or sets reaction of the reading engine on chunk with unknown ID. The default is ```UnknownChunkIdPolicy.ReadAsUnknownChunk```. If ```UnknownChunkIdPolicy.Abort``` is used an instance of the ```UnknownChunkIdException``` will be thrown if a chunk to be read has unknown ID.

The type of this property is ```UnknownChunkIdPolicy``` enum. Values are listed in the table below.

Value | Description
----- | -----------
ReadAsUnknownChunk | Read the chunk as ```UnknownChunk```.
Skip | Skip this chunk and go to the next one.
Abort | Abort reading and throw an ```UnknownChunkIdException```.

### MissedEndOfTrackPolicy

Gets or sets reaction of the reading engine on missed *End Of Track* message. The default is ```MissedEndOfTrackPolicy.Ignore```. If ```MissedEndOfTrackPolicy.Abort``` is used an instance of the ```MissedEndOfTrackMessageException``` will be thrown if track chunk doesn't end with *End Of Track* message. Although this message is not optional and therefore missing of it must be treated as error, you can try to read a track chunk relying on the chunk's size only.

The type of this property is ```MissedEndOfTrackPolicy``` enum. Values are listed in the table below.

Value | Description
----- | -----------
Ignore | Ignore missing of the *End Of Track* message and try to read a track chunk relying on the chunk's size.
Abort | Abort reading and throw an ```MissedEndOfTrackMessageException```.

### SilentNoteOnPolicy

Gets or sets reaction of the reading engine on *Note On* messages with velocity 0. The default is ```SilentNoteOnPolicy.NoteOff```. Although it is recommended to treat silent *Note On* message as *Note Off* you can turn this behavior off to get original message stored in the file.

The type of this property is ```SilentNoteOnPolicy``` enum. Values are listed in the table below.

Value | Description
----- | -----------
NoteOff | Read the *Note On* message with zero velocity as ```NoteOffMessage```.
NoteOn | Read the *Note On* message as ```NoteOnMessage```.

### InvalidChunkSizePolicy

Gets or sets reaction of the reading engine on difference between actual chunk's size and the one declared in its header. The default is ```InvalidChunkSizePolicy.Abort```. If ```InvalidChunkSizePolicy.Abort``` is used an instance of the ```InvalidChunkSizeException``` will be thrown if actual chunk's size differs from the one declared in chunk's header.

The type of this property is ```InvalidChunkSizePolicy``` enum. Values are listed in the table below.

Value | Description
----- | -----------
Abort | Abort reading and throw an ```InvalidChunkSizeException```.
Ignore | Ignore difference between actual chunk's size and the declared one.

### UnknownFileFormatPolicy

Gets or sets reaction of the reading engine on unknown file format stored in a header chunk. The default is ```UnknownFileFormatPolicy.Ignore```. If ```UnknownFileFormatPolicy.Abort``` is used an instance of the ```UnknownFileFormatException``` will be thrown if file format stored in a header chunk doesn't belong to values defined by the ```MidiFileFormat``` enumeration.

The type of this property is ```UnknownFileFormatPolicy``` enum. Values are listed in the table below.

Value | Description
----- | -----------
Ignore | Ignore unknown file format and try to read chunks.
Abort | Abort reading and throw an ```UnknownFileFormatException```.

### CustomChunksTypes

Gets or sets collection of custom chunks types. These types must be derived from the ```Chunk``` class and have parameterless constructor. No exception will be thrown if some types don't meet these requirements.

The type of this property is ```ChunkTypesCollection```.

Read the [Custom chunks](https://github.com/melanchall/drymidi/wiki/Custom-chunks) page to learn more about custom chunks support.

### CustomMetaMessagesTypes

Gets or sets collection of custom meta messages types. These types must be derived from the ```MetaMessage``` class and have parameterless constructor. No exception will be thrown while reading a MIDI file if some types don't meet these requirements.

The type of this property is ```MessageTypesCollection```.

Read the [Custom meta messages](https://github.com/melanchall/drymidi/wiki/Custom-meta-messages) page to learn more about custom meta messages support.