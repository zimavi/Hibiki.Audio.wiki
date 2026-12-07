**Hibiki Audio** (ヒビキ) is an audio engine for .NET: FFmpeg decodes, miniaudio plays, and everything in between,
including your effects, is C#.

```
source → decoder thread → ring buffer → your processors → safety stage → output device
         (FFmpeg)                       (audio thread)    (volume, limiter)  (miniaudio)
```

## Pages

- [[Getting Started]]: build it and play a file.
- [[Playback]]: the engine, its states, positions, events and devices.
- [[Audio Processing]]: effects, analysis taps and the rules of the audio thread.
- [[Formats]]: what it decodes and how exact it is.
- [[Custom Sources and Backends]]: generated audio, your own decoder or output.
- [[Dropouts and Latency]]: buffer settings, diagnostics and the garbage collector.
- [[Native Libraries and Licensing]]: what gets built, and what shipping it asks of you.

## Status: early

The API may change. Nothing is published as a package, so you use it from source.

| Works | Not yet |
|---|---|
| Playing files and .NET streams: play, pause, stop, seek, volume | Choosing another output device while running |
| Processors, callbacks and taps, changed while playing | NuGet packages |
| Your own decoder as a source | Gapless playback, crossfade |
| Choosing the output device when the engine is built | Playback speed, equalizer |
| Carrying on when the output device changes or is lost | |
| Diagnostics | |

Platforms are **win-x64** and **linux-x64**. Tests run against a virtual device and miniaudio's silent null device, so
they say nothing about how it sounds on your hardware.

Licensed under Apache-2.0. The native FFmpeg libraries are LGPL; see [[Native Libraries and Licensing]].
