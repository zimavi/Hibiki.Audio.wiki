## What gets built

| Library | Made by | From |
|---|---|---|
| `hibiki_miniaudio` | `scripts/build-native.ps1` or `.sh` | A small C wrapper over miniaudio 0.11.26 |
| `hibiki_stretch` | `scripts/build-native.ps1` or `.sh` | A small C wrapper over Signalsmith Stretch |
| `hibiki_ffmpeg` and FFmpeg's `avutil`, `avcodec`, `avformat`, `swresample` | `scripts/build-ffmpeg.sh` | A C wrapper over FFmpeg 9.0.3 |

They land under `runtimes/<rid>/native`. NuGet distributes the libraries in the three native packages, selecting the
appropriate RID when building or publishing your application. A source build copies the locally built libraries
through project references. The FFmpeg libraries carry a `-hibiki` suffix to distinguish them from system FFmpeg.

| RID | Audio output | Requirement |
|---|---|---|
| win-x64 | WASAPI | Windows x64 |
| linux-x64 | PulseAudio or ALSA | glibc 2.35 or newer |
| osx-arm64 | CoreAudio | macOS 15+, Apple Silicon |

Intel macOS, Linux ARM64 and Windows ARM64 native packages are not provided.

More detail:
[Hibiki.Audio.Native](https://github.com/zimavi/Hibiki.Audio/tree/master/Hibiki.Audio.Native).

## Licences

| Part | Licence |
|---|---|
| Hibiki Audio | Apache-2.0 |
| miniaudio | MIT No Attribution |
| Signalsmith Stretch and Linear | MIT: keep their license texts with copies of the library |
| FFmpeg, as built by the script | LGPL 2.1 or later (no GPL, nonfree or version3 parts) |

**If you distribute an application with these FFmpeg libraries, the LGPL applies to them.** In short, you are expected
to include its licence text and notice, to offer the source and build configuration of the libraries you ship, and to
let the user replace them with their own build. Keeping them as separate shared libraries, as Hibiki does, is part of
that. [FFmpeg's legal page](https://ffmpeg.org/legal.html) has a checklist. Patents on some codecs are a separate
matter from copyright licences.

## Corresponding source and notices

The native packages include Hibiki's LICENSE.txt and NOTICE, third-party notices,
licensing instructions, and the applicable third-party license under licenses/.
FFmpeg.Native also contains the verified original FFmpeg source archive, wrapper,
build script, test and per-RID build records in its source/ directory.

The [GitHub releases](https://github.com/zimavi/Hibiki.Audio/releases) provide
versioned native archives, the matching FFmpeg source tarball and build ZIP,
plus SHA256SUMS.txt. This avoids requiring a NuGet account to obtain the source.
See [[Packaging and Releasing]] for the asset layout.

For rebuilding, replacing the shared libraries and redistributing them, follow
[the detailed native licensing instructions](https://github.com/zimavi/Hibiki.Audio/blob/master/Hibiki.Audio.Native/LICENSING.md).
Keep the applicable notices and corresponding source available when shipping an
application, including NativeAOT applications. For replacement, keep the native
libraries separate and compatible with the wrapper; the instructions cover the
RID-specific and RID-independent output layouts.

This is a summary, not legal advice.
