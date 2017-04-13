# Reading a MIDI file

```MidiFile``` class contains two static methods to read a MIDI file:

1. ```Load``` reads a file specified by its full path;
1. ```Read``` reads a file from stream.

## MidiFile.Load

```csharp
public static MidiFile Load(string filePath, ReadingSettings settings = null)
```

*filePath*

*settings*

## MidiFile.Read

```csharp
public static MidiFile Read(Stream stream, ReadingSettings settings = null)
```

*stream*

*settings*