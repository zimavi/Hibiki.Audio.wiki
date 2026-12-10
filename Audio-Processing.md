Everything between decoding and output goes through `engine.Pipeline`. It can be changed at any time, also while
playing, from any thread except from inside a callback.

Samples are 32-bit float, **interleaved**: for stereo, left, right, left, right. A *frame* is one sample per channel.

## Three things you can register

| Kind | Can change audio | Has state and a lifetime | Register with |
|---|---|---|---|
| Callback | yes | no | `Register(stage, callback)` |
| Processor (`IAudioProcessor`) | yes | yes | `Register(stage, processor)` |
| Tap | no | no | `RegisterTap(stage, tap)` |

Each returns a registration. Disposing it removes the entry.

```csharp
// A callback: half volume.
var quieter = engine.Pipeline.Register(
    AudioPipelineStage.PostProcessing,
    (Span<float> samples, in AudioProcessingContext context) =>
    {
        for (var i = 0; i < samples.Length; i++)
            samples[i] *= 0.5f;
    });

quieter.Dispose(); // gone
```

## Order

Entries run by **stage**, then **priority**, then the order they were registered.

| Stage | Meant for |
|---|---|
| `Input` | Looking at the decoded audio before anything changes it |
| `PreProcessing` | Normalization, corrective equalization |
| `Character` | Tonal shaping, saturation |
| `Dynamics` | Compression, expansion |
| `Spatial` | Stereo image, crossfeed, reverb |
| `PostProcessing` | Final gain, balance, analysis of the result |

Priority is `First`, `Highest`, `High`, `Normal`, `Low`, `Lowest`, `Last`, or any `int`; lower runs first.

## Processors

Use a processor when the effect remembers something from one block to the next.

```csharp
using Hibiki.Audio;
using Hibiki.Audio.Pipeline;

/// <summary>A one-pole low-pass filter.</summary>
public sealed class LowPass(float amount) : IAudioProcessor
{
    private float[] _last = [];

    // Before the audio thread sees it. Allocate here.
    public void Prepare(AudioFormat format, int maximumBlockSize) => _last = new float[format.Channels];

    public void Process(Span<float> samples, in AudioProcessingContext context)
    {
        for (var i = 0; i < samples.Length; i++)
        {
            ref var last = ref _last[i % context.Channels];
            last += amount * (samples[i] - last);
            samples[i] = last;
        }
    }

    // After a seek, stop or underrun: forget the old audio.
    public void Reset() => Array.Clear(_last);

    public void Dispose()
    {
    }
}
```

```csharp
var lowPass = engine.Pipeline.Register(AudioPipelineStage.Character, new LowPass(0.2f));
```

**Registering hands the processor over.** The engine disposes it after you remove it, once the audio thread can no
longer reach it. Do not dispose it yourself, and register an instance only once. If `Register` throws, it is still
yours.

**Registering warms the processor up.** After `Prepare`, and still on your thread, `Register` calls `Process` once with a
full block of silence and then `Reset`. This gets the code compiled before the audio thread needs it. What this asks of a
processor:

- `Reset` leaves no trace of the silent block.
- Anything `Process` reports to the outside (a counter, a meter) will have seen one block that was not audio. Its
  `StreamGeneration` is 0, which no real block has.
- If `Process` or `Reset` throws here, `Register` throws and nothing is registered.

Code the silent block does not reach, such as a branch for loud samples only, is still compiled when it first runs.
Callbacks and taps are not warmed up: they have no `Reset`.

**Latency.** A processor that delays the sound (a lookahead, a linear-phase filter) says by how much in `LatencyFrames`, which the
engine reads once after `Prepare` (the default is 0). The engine adds up the processors in the chain and takes the sum off
`Position`, together with the limiter's and the device's delay, so the position is that of what is heard. A processor that was
removed or has thrown no longer counts. The tail still inside a processor when a source ends is not played out.

To change a parameter while playing, set a property that `Process` reads (a `volatile float`, for instance) and ramp
towards it inside the block, so that it does not click.

### Built in

`GainProcessor(gain)` and `BalanceProcessor(balance)` in `Hibiki.Audio.Processors`. Their `Gain` and `Balance` can be
set from any thread. Balance only acts on stereo.

### Parametric equalizer

```csharp
var equalizer = new ParametricEqualizer
{
    Bands =
    [
        new EqualizerBand(EqualizerFilterType.HighPass, 30, Slope: 24),
        new EqualizerBand(EqualizerFilterType.LowShelf, 100, GainDb: 3),
        new EqualizerBand(EqualizerFilterType.Peak, 2500, GainDb: -2, Q: 1.4),
    ],
};
engine.Pipeline.Register(AudioPipelineStage.Character, equalizer);
```

Up to 32 bands, applied alike to every channel. Setting `Bands` replaces the whole list, from any thread, and the change
is spread over one block.

| Type | `GainDb` | `Q` | `Slope` |
|---|---|---|---|
| `Peak` | yes | width, higher is narrower | |
| `LowShelf`, `HighShelf` | yes | shape of the transition | |
| `LowPass`, `HighPass` | | resonance at the corner; the default is flat | 12, 24, 36 or 48 dB per octave |
| `Notch` | | width, higher is narrower | |

Gain is -60 to 60 dB and Q 0.01 to 100. A band with `Enabled: false`, or at or above half the sample rate, does nothing.

**Preamp.** `AutoPreamp` is on by default: it turns the audio down by the highest point of the combined curve, and never
up. `PreampDb` is added on top. The automatic part is exact for steady tones; transients can overshoot it, and the
engine's limiter catches those.

**Drawing the curve.** `GetResponseDb(frequency, sampleRate)` gives what the bands do at a frequency, without the preamp,
and `GetPreampDb(sampleRate)` the preamp applied. Use `engine.Format.SampleRate`.

### Reverb

```csharp
var reverb = new ReverbProcessor { RoomSize = 0.8f, Wet = 0.2f };
engine.Pipeline.Register(AudioPipelineStage.Spatial, reverb);
```

It is Freeverb, with its five controls, each from 0 to 1 and settable from any thread:

| Property | Default | Meaning |
|---|---|---|
| `RoomSize` | 0.5 | How long the reverb takes to die away |
| `Damping` | 0.5 | How quickly the high frequencies die away |
| `Wet` | 0.1 | Level of the reverb |
| `Dry` | 1 | Level of the original |
| `Width` | 1 | How far apart the two sides of the reverb are |

The defaults are a light room over the untouched original. Mono gets a mono reverb; with more than two channels only the
first two are processed. What is still ringing when the source ends is cut off.

## Changing several things at once

```csharp
IAudioRegistration? first = null, second = null;
engine.Pipeline.Update(() =>
{
    first = engine.Pipeline.Register(AudioPipelineStage.PreProcessing, new GainProcessor(0.7f));
    second = engine.Pipeline.Register(AudioPipelineStage.Character, new LowPass(0.3f));
});
```

All changes take effect at the same block, or none do if the action throws. Keep it short and do not wait for anything
inside it.

## Changes do not click

While audio plays, a processor or callback fades in and out over 5 ms between its input and its output. So a removed one
runs a moment longer. After a pause the fade happens on resuming; after a seek, stop or open there is none. Taps do not
fade.

## What the context tells you

| Field | Meaning |
|---|---|
| `SampleRate`, `Channels`, `FrameCount` | The block. Its span holds `FrameCount * Channels` samples |
| `FramePosition` | Where the block's first frame is in the source, in frames of the engine's rate |
| `StreamGeneration` | Changes on open, seek and stop |
| `IsDiscontinuity` | The block does not continue the one before |
| `Stage` | The stage this entry was registered at |

`FramePosition` is what to use for anything tied to the song's timeline. It is ahead of what is heard by the safety
stage and the device buffer.

At a [[speed|Playback]] other than 1, one block covers more or less of the source than its `FrameCount`. Do not work out
the position by adding up frame counts.

## Analysis on another thread

A tap runs on the audio thread, where a spectrum or a meter has no business doing its work. `AudioTapBuffer` carries
the blocks across:

```csharp
using Hibiki.Audio.Analysis;

var buffer = new AudioTapBuffer(engine.Format, maximumBlockSize: 512, capacity: 32); // 512: the engine's period
engine.Pipeline.RegisterTap(AudioPipelineStage.PostProcessing, buffer.Write);

// On your own thread or timer:
var samples = new float[buffer.MaximumSamples];
while (buffer.TryRead(samples, out var count, out var context))
{
    var peak = 0f;
    foreach (var sample in samples.AsSpan(0, count))
        peak = Math.Max(peak, Math.Abs(sample));
}
```

If you read too slowly, new blocks are dropped and counted in `DroppedBlocks`; playback never waits. One buffer has one
reader.

## Rules of the audio thread

Callbacks, `Process`, `Reset` and taps must **not allocate, lock, wait, do I/O or keep the span**. A block is about 10 ms
long, and everything has to finish well within it. Watch for hidden allocations: LINQ, closures made inside the
callback, string formatting, boxing.

The first call of a callback or tap may be compiled just in time on the audio thread, which can make that one block slow.
Processors are warmed up when registered, see above.

## When something throws

A processor or callback that throws leaves that block silent and is not called again. A tap that throws is dropped
without silencing anything. Either way the rest keeps playing, the registration shows `IsBypassed` and `Failure`, and
the engine raises `Error` once.
