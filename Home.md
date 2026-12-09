**Hibiki Audio** (ヒビキ) is an audio engine for .NET: FFmpeg decodes, miniaudio plays, and everything in between,
including your effects, is C#.

```
source → decoder thread → ring buffer → your processors → safety stage → output device
         (FFmpeg)                       (audio thread)    (volume, limiter)  (miniaudio)
```

## Pages

- [[Getting Started]]: install it from NuGet or build it and play a file.
- [[Playback]]: the engine, its states, positions, events and devices.
- [[Audio Processing]]: effects, analysis taps and the rules of the audio thread.
- [[Formats]]: what it decodes and how exact it is.
- [[Custom Sources and Backends]]: generated audio, your own decoder or output.
- [[Dropouts and Latency]]: buffer settings, diagnostics and the garbage collector.
- [[Native Libraries and Licensing]]: what gets built, and what shipping it asks of you.
- [[Packaging and Releasing]]: package selection, versions and release assets.

## Status: early

The API may change. Prerelease packages are on NuGet; see [[Getting Started]] to install them, or build from source.

| Works | Not yet |
|---|---|
| Playing files and .NET streams: play, pause, stop, seek, volume | Crossfade on a manual skip |
| Gapless playback and crossfade into a queued source | |
| Processors, callbacks and taps, changed while playing | |
| Parametric equalizer and reverb | |
| Playback speed, keeping or shifting the pitch | |
| Your own decoder as a source | |
| Choosing the output device, also while playing | |
| Carrying on when the output device changes or is lost | |
| Diagnostics | |

Supported targets are **win-x64**, **linux-x64** (glibc 2.35+) and **osx-arm64** (Apple Silicon, macOS 15+).
CI uses virtual and silent null devices, so automated tests do not establish audio quality on your hardware.

Licensed under Apache-2.0. The native FFmpeg libraries are LGPL; see [[Native Libraries and Licensing]].
