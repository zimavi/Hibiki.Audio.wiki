## The one limitation to know about

Your processors, and the engine's own mixing, are C# and run inside the output device's callback. A .NET garbage
collection pauses every managed thread, that one too. A pause longer than the device buffer holds is heard as a gap.

Hibiki's audio path allocates nothing, but the pause comes from whatever your **whole process** allocates, and Hibiki
cannot prevent it. It never changes GC settings.

## What to do in your application

- **Do not churn large objects while audio plays.** Reuse arrays of 85,000 bytes or more, or rent them from
  `ArrayPool<T>.Shared`: decoded images, file and network buffers, large temporary collections.
- **Consider `GCSettings.LatencyMode = GCLatencyMode.SustainedLowLatency` while playing**, and restore it afterwards.
  The heap can grow further, so watch memory.
- **Keep Workstation GC**, the default for desktop applications.
- **Do not call `GC.Collect`** during playback.

The measurements behind this advice are in the
[README](https://github.com/zimavi/Hibiki.Audio#garbage-collection-and-the-audio-callback). They come from a synthetic
stress load on one Windows machine, not from a real application.

## Buffers

| Setting | Default | Effect of more |
|---|---|---|
| `MiniaudioOutputBackend.Periods` | 6 | Survives longer pauses; more delay between a change and hearing it |
| `WithPeriod(frames)` | 512 | Fewer, larger callbacks and device buffer; also the largest block a processor gets |
| `WithRing(length, prefill)` | 500 ms, 100 ms | Longer ring: more slack for a slow disk. Longer prefill: slower start and seek |

The device buffer is periods × period size: 64 ms at 48 kHz by default. To change the periods, create the backend
yourself:

```csharp
var output = MiniaudioOutputBackend.Create();
output.Periods = 8;
await using var engine = new AudioEngineBuilder().UseOutput(output).UseFFmpeg().Build();
```

No buffer covers a collection of a second or more.

## Finding out what is wrong

```csharp
var d = engine.GetDiagnostics();
Console.WriteLine($"late {d.LateCallbacks}, underruns {d.Underruns}, longest callback {d.LongestCallback.TotalMilliseconds:0.0} ms");
```

| Figure | If it grows |
|---|---|
| `LateCallbacks` | The device ran dry: usually a GC pause, or a busy machine |
| `Underruns`, `UnderrunFrames` | The decoder did not keep up: slow storage, or a slow custom decoder |
| `LongestCallback` | Your processors are slow (compare it with the period: about 10 ms by default) |
| `LongestCallbackGap` | The longest wait between two callbacks |
| `BypassedProcessors` | Something of yours threw; see its registration's `Failure` |

`DeviceBuffer`, `Buffered` and `DecodedPosition` show what is queued. Counts are since the engine was built.

To test your own load, `Hibiki.Audio.DropoutTest` takes it as options (`--help`), and `scripts/dropout-sweep.ps1` and
`scripts/gc-compare.ps1` compare buffer sizes and GC modes.
