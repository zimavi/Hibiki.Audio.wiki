## Which package?

For most applications, use the Full meta-package. It aggregates the default
decoder and output backend and time stretching without containing a managed assembly of its own.
Install it with:

```bash
dotnet add package Hibiki.Audio.Full --prerelease
```

| NuGet package | Purpose |
|---|---|
| Hibiki.Audio | Core engine, DSP and backend contracts; no native dependencies |
| Hibiki.Audio.Miniaudio | Managed miniaudio output backend |
| Hibiki.Audio.FFmpeg | Managed FFmpeg decoding backend |
| Hibiki.Audio.Stretch | Keeping and shifting pitch |
| Hibiki.Audio.Miniaudio.Native | Platform-specific output libraries |
| Hibiki.Audio.Stretch.Native | Platform-specific Signalsmith Stretch libraries |
| Hibiki.Audio.FFmpeg.Native | Platform-specific decoder libraries and corresponding FFmpeg source |
| Hibiki.Audio.Full | Convenience package bringing both managed backends, time stretching and their dependencies |

The backend packages reference the core and their corresponding native package.
The Full package transitively resolves all of them. If implementing your own
output or decoder, select only the packages you need; see
[[Custom Sources and Backends]].

## Platform selection

All managed packages target .NET 10. Each native package includes three
runtime identifiers:

- win-x64 — WASAPI output.
- linux-x64 — PulseAudio/ALSA output; glibc 2.35 or later.
- osx-arm64 — CoreAudio output; Apple Silicon and macOS 15 or later.

NuGet selects the platform's runtime assets. The libraries remain shared native
libraries, including when your application is published with NativeAOT.
A native compiler is not needed for ordinary managed package consumption;
NativeAOT publishing requires the relevant platform toolchain.

The managed code packages include XML API documentation and symbol packages
with Source Link. Native packages and the Full meta-package do not contain
managed code assemblies.

## Versions

Five managed packages share the root version.txt. The three native packages
have independent version.txt files. The first release of each package
is 0.1.0-alpha.1, except Hibiki.Audio.Stretch, which starts at 0.1.0-alpha.3. A managed-only update can keep the native package versions
unchanged. Release CI will then download and test the exact published native
packages rather than publish rebuilt binaries under an existing version.

Use the NuGet package pages to select an available release. A tag or an
Actions artifact alone does not mean that a package has been published.

## Release assets

The [GitHub release page](https://github.com/zimavi/Hibiki.Audio/releases)
provides one ZIP per native component and supported RID, containing the
libraries and applicable licenses/notices. It also provides the matching
FFmpeg source tarball and build ZIP (script, wrapper and build records), and a
SHA256SUMS.txt manifest. The versioned names identify the native version even
when its version differs from the managed release.

The FFmpeg Native NuGet package contains the same corresponding source.
For licensing, replacement and rebuilding, see [[Native Libraries and Licensing]].

## For maintainers

See the repository's [release guide](https://github.com/zimavi/Hibiki.Audio/blob/master/RELEASING.md)
for version updates, Trusted Publishing configuration, dry runs and release
tags. The publishing workflow requires the full cross-platform CI gate,
including package-only JIT and NativeAOT consumer tests. A manual run creates
test artifacts but does not publish.
