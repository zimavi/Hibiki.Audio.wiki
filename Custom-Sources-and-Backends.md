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
- All members are called from the engine's decoder thread, never two at once. The engine disposes the decoder.

## Your own backends

The engine knows its backends only through the interfaces in `Hibiki.Audio.Backends`.

**Decoder backend** (`IAudioDecoderBackend`): turns a file or stream source into an `IAudioDecoder`. Register it with
`UseDecoder`.

**Output backend** (`IAudioOutputBackend`): lists devices and opens an `IAudioOutputDevice`, which calls
`IAudioRenderer.Render` on its audio thread to get audio. Register it with `UseOutput`. Two things matter:

- `Stop` and `Dispose` of a device must not return while a callback is still running.
- A started device must keep calling `Render`. The engine takes one that stops for about a second as lost and replaces
  it. Raise `Notified` with `Rerouted` if you move the stream yourself.

## Streams

`AudioSource.FromStream` exists, but the FFmpeg backend does not support it yet and `OpenAsync` throws
`NotSupportedException`. A backend of your own can accept streams.
