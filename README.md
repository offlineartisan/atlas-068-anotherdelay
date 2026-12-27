# atlas-068-anotherdelay

Tape delay with flutter, wow, saturation & reverb

## Background

Built from [dllim/anotherdelay](https://github.com/dllim/anotherdelay) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-068-anotherdelay/releases) page:

- **Linux (`x86_64`)**: `atlas-068-anotherdelay-linux-x86_64.clap.tar.gz` — extract `atlas-068-anotherdelay.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-068-anotherdelay-macos-arm64.clap.tar.gz` — extract `atlas-068-anotherdelay.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=68 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_068_anotherdelay.so` to `atlas-068-anotherdelay.clap`.
On macOS, package `target/release/libatlas_068_anotherdelay.dylib` into `atlas-068-anotherdelay.clap/Contents/MacOS/atlas-068-anotherdelay`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
