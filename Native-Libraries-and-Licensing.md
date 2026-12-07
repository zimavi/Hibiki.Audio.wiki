## What gets built

| Library | Made by | From |
|---|---|---|
| `hibiki_miniaudio` | `scripts/build-native.ps1` or `.sh` | A small C wrapper over miniaudio 0.11.26 |
| `hibiki_ffmpeg` and FFmpeg's `avutil`, `avcodec`, `avformat`, `swresample` | `scripts/build-ffmpeg.sh` | A C wrapper over FFmpeg 9.0.3 |

They land under `runtimes/<rid>/native`, and projects that reference the backends copy them to their output. The FFmpeg
libraries carry a `-hibiki` suffix, so they are not confused with another FFmpeg on the system.

The linux-x64 FFmpeg libraries need glibc 2.35 or newer. miniaudio uses WASAPI on Windows and PulseAudio or ALSA on
Linux.

More detail:
[Hibiki.Audio.Native](https://github.com/zimavi/Hibiki.Audio/tree/master/Hibiki.Audio.Native).

## Licences

| Part | Licence |
|---|---|
| Hibiki Audio | Apache-2.0 |
| miniaudio | MIT No Attribution |
| FFmpeg, as built by the script | LGPL 2.1 or later (no GPL, nonfree or version3 parts) |

**If you distribute an application with these FFmpeg libraries, the LGPL applies to them.** In short, you are expected
to include its licence text and notice, to offer the source and build configuration of the libraries you ship, and to
let the user replace them with their own build. Keeping them as separate shared libraries, as Hibiki does, is part of
that. [FFmpeg's legal page](https://ffmpeg.org/legal.html) has a checklist. Patents on some codecs are a separate
matter from copyright licences.

This is a summary, not legal advice. The repository does not yet include a ready-made notice package for redistribution.
