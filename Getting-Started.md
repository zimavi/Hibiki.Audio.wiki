## What you need

- .NET 10 SDK.
- **Windows:** CMake and Visual Studio with C++ (for the output library), and WSL with `gcc make nasm pkg-config curl
  xz-utils mingw-w64` (for FFmpeg).
- **Linux:** CMake, gcc, make, nasm, pkg-config, curl and xz, plus mingw-w64 if you also want the Windows libraries.

## Build the native libraries

They are not in the repository. From the repository folder, on Windows:

```
pwsh scripts/build-native.ps1                 # output (miniaudio)
wsl bash scripts/build-ffmpeg.sh              # decoding (FFmpeg), for Windows and Linux
```

On Linux:

```
bash scripts/build-native.sh
bash scripts/build-ffmpeg.sh linux-x64        # leave out "linux-x64" to build both
```

The FFmpeg script downloads the FFmpeg source and checks it against a pinned SHA-256.

## Try it

```
dotnet run --project Hibiki.Audio.Player -c Release -- "path/to/song.flac"
```

The player prints its keys: play/pause, seek, volume, a few crude effects and a line of diagnostics.

## Use it in your application

Reference the two backends; they bring the core with them, and the native libraries are copied to your output folder.

```
dotnet add reference path/to/Hibiki.Audio/Hibiki.Audio.FFmpeg/Hibiki.Audio.FFmpeg.csproj
dotnet add reference path/to/Hibiki.Audio/Hibiki.Audio.Miniaudio/Hibiki.Audio.Miniaudio.csproj
```

Play a file to its end:

```csharp
using Hibiki.Audio;
using Hibiki.Audio.FFmpeg;
using Hibiki.Audio.Miniaudio;

await using var engine = new AudioEngineBuilder()
    .UseMiniaudio()   // output
    .UseFFmpeg()      // decoding
    .Build();

var finished = new TaskCompletionSource();
engine.Ended += (_, _) => finished.TrySetResult();
engine.Error += (_, e) => finished.TrySetException(e.Exception);

await engine.OpenAsync(AudioSource.FromFile("song.flac"));
await engine.PlayAsync();
await finished.Task;
```

`Build` opens the output device, so it throws `AudioBackendException` if there is none or a native library is missing.
`Error` also reports problems that do not stop playback (see [[Playback]]); this short example stops waiting on any of
them.

Next: [[Playback]].
