One `AudioEngine` plays one source at a time through one output device, and can go on to the next without a gap.

## Building an engine

```csharp
await using var engine = new AudioEngineBuilder()
    .UseMiniaudio()
    .UseFFmpeg()
    .WithFormat(new AudioFormat(48000, 2))                                   // the default
    .WithRing(TimeSpan.FromMilliseconds(500), TimeSpan.FromMilliseconds(100)) // the default
    .WithPeriod(512)                                                          // the default
    .Build();
```

The **format** is fixed for the engine's life. Every source is converted to it and every processor sees it. For ring and
period, see [[Dropouts and Latency]].

## Commands

| Command | What it does |
|---|---|
| `OpenAsync(source)` | Closes what is open, opens the source and stays `Stopped` at the start |
| `PlayAsync()` | Plays from where it is; from the start if the source had ended |
| `PauseAsync()` | Fades out and holds the position |
| `StopAsync()` | Stops and rewinds. A source that cannot seek is closed instead |
| `SeekAsync(position)` | Moves there and carries on in the same state; after `Ended` it becomes `Paused` |
| `SetNextAsync(source)` | Sets what follows without a gap; `null` clears it. See [Gapless playback](#gapless-playback) |
| `SetNextAsync(source, crossfade)` | The same, fading from one into the other. See [Crossfade](#crossfade) |
| `CloseAsync()` | Releases the source and stops the device |
| `DisposeAsync()` | Closes, stops the engine's threads and releases the backends and processors |

Commands run one at a time, in the order you call them (`SetNextAsync` lets others run while it opens). Asking for what already is (play while playing) does nothing.
A command that makes no sense (play with nothing open) throws `InvalidOperationException`.

If `OpenAsync` fails, the engine stays `Closed` and throws what the decoder threw: `FileNotFoundException`,
`IOException` for a file or [[stream|Custom Sources and Backends]] it cannot read.

To give up on a slow open, cancel the token you passed: `OpenAsync` throws `OperationCanceledException` and the engine is
`Closed`, with whatever was open before gone too. A read already under way has to return first. Cancelling while
`OpenAsync` is still waiting for an earlier command changes nothing.

## States

```
Closed ──open──▶ Stopped ──play──▶ Playing ◀──play/pause──▶ Paused
                                      │
                                      └──end of source──▶ Ended
any open state ──failure──▶ Faulted   (leave it with OpenAsync or CloseAsync)
```

## Events

`StateChanged`, `Advanced`, `Ended`, `Error` and `DeviceChanged` are raised one after another on a thread of the engine's own. A handler may call
the engine, and an exception it throws is ignored. **In a UI application, switch to the UI thread yourself.**

Once `DisposeAsync` has begun, no further event is raised (after 0.1.0-alpha.4). A handler that was already awaiting the
engine then still gets `ObjectDisposedException`.

`Error` means either that playback failed (the state is then `Faulted`) or that something went wrong which did not stop
it, such as a processor that threw. Check `State` to tell them apart.

```csharp
engine.Error += (_, e) =>
{
    if (engine.State == AudioEngineState.Faulted)
        Console.WriteLine($"Playback failed: {e.Exception.Message}");
    else
        Console.WriteLine($"Still playing, but: {e.Exception.Message}");
};
```

## Gapless playback

Give the engine the next source while the current one plays. Its audio follows on directly, and your processors and
the device see one stream.

```csharp
engine.Advanced += async (_, e) =>
{
    // e.Source is now playing. Position, Duration and SourceInfo are its own.
    await engine.SetNextAsync(PickTheOneAfter(e.Source));   // your queue
};

await engine.OpenAsync(first);
await engine.SetNextAsync(second);
await engine.PlayAsync();
```

- The source is opened during `SetNextAsync`, away from the decoder, so a slow open does not interrupt playback. If it
  cannot be opened the call throws and what was set before stays.
- `Advanced` is raised each time playback moves on. `Ended` is raised only when nothing follows.
- Seeking and `StopAsync` keep the next source. `OpenAsync` and `CloseAsync` drop it, as does `StopAsync` on a source
  that cannot seek, since it closes it.
- A later `SetNextAsync` replaces the earlier choice, and cancels one still opening.
- The engine reads a little ahead of what you hear. In the last fraction of a second the next source can no longer be
  replaced or cleared: it plays, `Advanced` says which it is, and a replacement follows it.
- Set after the current source has ended, the new one starts at once, with a gap.
- If the next source opens but turns out to hold no audio, `Error` is raised and the current one ends as usual.

How clean a join is depends on the files. Raw AAC, WMA and Musepack add or lose samples at the edges (see
[[Formats]]), and so does an MP3 that does not record what its encoder added. To try it, give the console player several
files.

## Crossfade

*After 0.1.0-alpha.4.* Pass a length when you set the next source, up to 30 seconds. It fades in over the end of the
current one, at equal power so that the loudness holds.

```csharp
await engine.SetNextAsync(next, TimeSpan.FromSeconds(6));
await engine.SetNextAsync(next);                            // no fade: gapless
```

- The length belongs to that one change, so you can keep a live album gapless and fade elsewhere.
- `Advanced` is raised, and `Position` and `Duration` turn to the new source, **as the fade begins**. A seek from then
  on goes to the new source and drops the rest of the old one.
- The fade is never longer than half of either source.
- The current source must be seekable and say its length. Otherwise the next one follows without a gap.
- The engine reads ahead by its ring (500 ms by default). Set the next source earlier than that before the fade is due;
  later the fade is shorter, or there is none.
- The length is in source time, so a fade passes faster at a higher `Speed`.
- Only changes to a source set this way fade. `OpenAsync`, as for a skip, does not.

To try it, give the console player `--crossfade 6` and several files.

## Gain per source

*After 0.1.0-alpha.4.* `AudioSource.Gain` is a factor on that source's samples, for loudness normalisation such as
ReplayGain. Each source keeps its own, through a gapless change and during a crossfade, which a processor in the
pipeline cannot do: there the two are already mixed.

```csharp
var source = AudioSource.FromFile(path);
source.Gain = 0.7f;                                         // 1 is unchanged; above 1 the limiter takes the peaks
```

It is applied as the source is decoded, so a change during playback is heard about the length of the ring later.

## Position and duration

| Property | Meaning |
|---|---|
| `Position` | Where the listener is. An estimate: the device's own delay is not measured. Use this for the UI |
| `RenderedPosition` | The audio last handed to the processors, ahead of what is heard |
| `DecodedPosition` | How far the decoder has read |
| `Duration` | The source's length, or `null` when unknown. For some files an estimate (see [[Formats]]) |

There is no position event: poll `Position` at the rate your UI needs.

`SourceInfo` describes the file itself, not what the engine plays: codec, sample rate, channels, bit depth (lossless
only) and bit rate. `CanSeek` says whether `SeekAsync` will work.

## Volume

`engine.Volume` is a linear factor: 1 leaves the audio as it is, 0 is silence, above 1 boosts. It may be set at any
time, from any thread, and changes over 5 ms.

After your processors and the volume comes a safety stage that is always on: invalid samples (NaN, infinity) become
silence, and a limiter keeps peaks under full scale. Audio already under it passes unchanged, delayed by 5 ms.

## Speed and pitch

`engine.Speed` runs from 0.5 to 2, with 1 as recorded, and the pitch moves with it. It may be set at any time, from any
thread, and stays set when you open another source.

`Position` and `Duration` stay in the source's own time: at 2x, `Position` moves two seconds every second.

To keep the pitch, or to shift it on its own, add time stretching (package `Hibiki.Audio.Stretch`, part of
`Hibiki.Audio.Full`):

```csharp
using Hibiki.Audio.Stretch;

await using var engine = new AudioEngineBuilder().UseMiniaudio().UseFFmpeg().UseStretch().Build();
engine.Speed = 1.25;
engine.KeepPitch = true;  // off by default
engine.PitchShift = -2;   // semitones, -12 to 12
```

| Property | Meaning |
|---|---|
| `SupportsPitch` | Whether the engine has a time stretcher. Without one, the two below throw `NotSupportedException` |
| `KeepPitch` | A change of speed leaves the pitch alone |
| `PitchShift` | Moves the pitch without changing the speed. With `KeepPitch` off it comes on top of what the speed does |

The stretcher only runs when the pitch needs it; otherwise speed is plain resampling. It reads about 60 ms ahead, so
starts and seeks wait for a little more audio, and a change takes about that long to settle. Stretched audio is
processed audio: listen for yourself at the speeds you care about.

## Output devices

The device is chosen when the engine is built. To list devices, create the backend yourself:

```csharp
var output = MiniaudioOutputBackend.Create();
foreach (var device in output.GetDevices())
    Console.WriteLine($"{device.Name}{(device.IsDefault ? " (default)" : "")}: {device.Id}");

var chosen = output.GetDevices()[0];
await using var engine = new AudioEngineBuilder()
    .UseOutput(output, chosen.Id)   // the engine now owns the backend
    .UseFFmpeg()
    .Build();
```

An id stays the same for the same device across runs, so it can be saved. A saved device may be gone next time:
`Build` then throws `AudioBackendException`, and passing no id uses the system default.

### When the output changes

Playback carries on, in the same state and at the same position, when:

- the system moves the stream (you change the default output, or a tool such as SteelSeries Sonar moves the app);
- the device stops, for instance because it was unplugged. After a second or so without being asked for audio, the
  engine opens it again, or the default device if it cannot.

`DeviceChanged` is raised, possibly more than once for one change. After falling back to the default the engine gives up
the earlier choice and stays there, even if that device comes back. If no device can be opened after several tries, the
engine goes to `Faulted`; `OpenAsync` tries again.

### Switching while running

```csharp
var chosen = engine.GetDevices().First(d => d.IsDefault);   // or whichever the user picks
await engine.SetDeviceAsync(chosen.Id);
await engine.SetDeviceAsync(null);                          // follow the system default again
```

Playback carries on in the same state and at the same position, fading out of one device and into the other, with a short
gap (about 150 ms on the one machine tried). If the device cannot be opened or started, `SetDeviceAsync` throws
`AudioBackendException` and nothing changes.

`CurrentDevice` gives the name of the device in use, with the id you chose, or an empty id when following the system
default. It asks the audio system each time, so read it on `DeviceChanged` rather than continually.

`DeviceFormat` (after 0.1.0-alpha.4) gives the rate and channels the device itself runs at. These can differ from the
engine's `Format`; the audio system converts. Read it on `DeviceChanged` too.
