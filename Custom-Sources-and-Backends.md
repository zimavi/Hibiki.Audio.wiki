## Your own source

For generated audio, or a format FFmpeg does not know, implement `IAudioDecoder` and wrap it with
`AudioSource.FromDecoder`. No decoder backend is needed for this.

```csharp
using Hibiki.Audio;
using Hibiki.Audio.Backends;

/// <summary>A quiet tone of a given length.</summary>
public sealed class Tone(AudioFormat format, double frequency, long length) : IAudioDecoder
{
    private long _frame;

    public AudioSourceInfo Info { get; } = new("tone", format.SampleRate, format.Channels);

    public long? Length => length;

    public bool CanSeek => true;

    public int Read(Span<float> destination)
    {
        var frames = (int)Math.Min(destination.Length / format.Channels, length - _frame);
        for (var i = 0; i < frames; i++)
        {
            var value = (float)(0.2 * Math.Sin(2 * Math.PI * frequency * (_frame + i) / format.SampleRate));
            destination.Slice(i * format.Channels, format.Channels).Fill(value);
        }

        _frame += frames;
        return frames; // 0 means the end
    }

    public void Seek(long frame) => _frame = Math.Min(frame, length);

    public void Dispose()
    {
    }
}
```

```csharp
var source = AudioSource.FromDecoder(format => new Tone(format, 440, format.SampleRate * 5L));
await engine.OpenAsync(source);
await engine.PlayAsync();
```

The rules a decoder has to keep:

- Deliver **exactly the engine's format**, which the factory is given. The engine does not resample.
- `Read` returns whole frames. It may return fewer than asked, but 0 only at the end. It may block.
- `Seek` is exact; `Length` and `Seek` count frames of the engine's format.
- Throw only when the source is beyond saving: the engine then goes to `Faulted`.
- No two members are called at once, but not always from one thread: reading and seeking happen on the engine's decoder
  thread, while a decoder for `SetNextAsync` is created on another. The engine disposes the decoder.

## Your own backends

The engine knows its backends only through the interfaces in `Hibiki.Audio.Backends`.

**Decoder backend** (`IAudioDecoderBackend`): turns a file or stream source into an `IAudioDecoder`. Register it with
`UseDecoder`. `Open` gets the token given to `OpenAsync`, so stop part-way if you can. A `FromDecoder` factory gets none:
capture your own if it is slow. For `SetNextAsync`, `Open` runs while an earlier decoder is being read on another
thread.

**Output backend** (`IAudioOutputBackend`): lists devices and opens an `IAudioOutputDevice`, which calls
`IAudioRenderer.Render` on its audio thread to get audio. Register it with `UseOutput`. Two things matter:

- `Stop` and `Dispose` of a device must not return while a callback is still running.
- `Open` is called while another device is still running, to switch between them, and `GetDevices` from any thread.
- A started device must keep calling `Render`. The engine takes one that stops for about a second as lost and replaces
  it. Raise `Notified` with `Rerouted` if you move the stream yourself.

**Time stretcher** (`ITimeStretcher`): changes speed and pitch separately. Register it with `UseTimeStretcher`. All
members but `Configure` and `Dispose` run on the audio thread, so they must not block or allocate. The engine disposes
it.

## Streams

The engine can play any readable .NET `Stream`:

```csharp
await engine.OpenAsync(AudioSource.FromStream(File.OpenRead("song.flac")));
```

- The stream is read from where it is when opened, on threads of the engine's own. A source made with `FromStream` can
  be opened once.
- The engine disposes the stream when done with it, and also when `OpenAsync` or
  `SetNextAsync` fails. `leaveOpen: true` keeps it yours.
- A stream that can seek behaves like a file. An MP3 without a Xing or VBRI header, raw AAC and Musepack are read
  through when opened, to find their length: over a network that means fetching all of it first.
- A stream that cannot seek plays once through: `CanSeek` is false, `StopAsync` closes it and `Duration` may be null.
  Musepack and an `.m4a` with its index at the end cannot be played this way, and `OpenAsync` throws.
- If the stream throws, that is a failure and not the end: `OpenAsync` throws, or the engine goes to `Faulted`, with an
  `IOException` whose inner exception is the stream's.
- Only the engine's ring of decoded audio (half a second by default) is read ahead, so a slow stream is heard as gaps.
  While a `Read` is blocked, seek, stop, close and a cancelled `OpenAsync` wait for it: give network streams a
  timeout.
