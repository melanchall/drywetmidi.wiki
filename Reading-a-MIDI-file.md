```MidiFile``` class contains two static methods to read a MIDI file:

1. ```Load``` reads a file specified by its full path;
1. ```Read``` reads a file from stream.

## MidiFile.Load

Loads a MIDI file specified by its full path.

```csharp
public static MidiFile Load(string filePath, ReadingSettings settings = null)
```

### Parameters

Name | Type | Description
---- | ---- | -----------
filePath | [string](https://msdn.microsoft.com/library/system.string(v=vs.110).aspx) | Path to the file to load.
settings | Melanchall.DryMidi.ReadingSettings | Settings according to which the file must be loaded.

### Return value

An instance of the MidiFile representing a MIDI file.

### Exceptions

Type | Description
---- | -----------
[ArgumentException](https://msdn.microsoft.com/library/system.argumentexception(v=vs.110).aspx) | *filePath* is a zero-length string, contains only white space, or contains one or more invalid characters as defined by System.IO.Path.InvalidPathChars.
[ArgumentNullException](https://msdn.microsoft.com/library/system.argumentnullexception(v=vs.110).aspx) | *filePath* is null.
[PathTooLongException](https://msdn.microsoft.com/library/system.io.pathtoolongexception(v=vs.110).aspx) | The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.
[DirectoryNotFoundException](https://msdn.microsoft.com/library/system.io.directorynotfoundexception(v=vs.110).aspx) | The specified path is invalid, (for example, it is on an unmapped drive).
[IOException](https://msdn.microsoft.com/library/system.io.ioexception(v=vs.110).aspx) | An I/O error occurred while loading the file.
[NotSupportedException](https://msdn.microsoft.com/library/system.notsupportedexception(v=vs.110).aspx) | *filePath* is in an invalid format.
[UnauthorizedAccessException](https://msdn.microsoft.com/library/system.unauthorizedaccessexception(v=vs.110).aspx) | This operation is not supported on the current platform. *-or-* *filePath* specified a directory. *-or-* The caller does not have the required permission.
Melanchall.DryMidi.NoHeaderChunkException | There is no header chunk in a file.
Melanchall.DryMidi.InvalidChunkSizeException | Actual header or track chunk's size differs from the one declared in its header and that should be treated as error according to the *settings*.
Melanchall.DryMidi.UnknownChunkIdException | Chunk to be read has unknown ID and that should be treated as error accordng to the *settings*.
Melanchall.DryMidi.UnexpectedTrackChunksCountException | Actual track chunks count differs from the expected one and that should be treated as error according to the specified *settings*.

## MidiFile.Read

```csharp
public static MidiFile Read(Stream stream, ReadingSettings settings = null)
```

*stream*

*settings*