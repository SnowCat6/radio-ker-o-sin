<!-- Public README. Author: SnowCat. Media paths are relative. -->

<div align="center">

<img src="assets/brand/banner-1280x320.png" width="100%" alt="Radio KER-O-SIN">

**A radio station that writes its own songs — and runs entirely on your Mac.**

[English](README.md) · [Русский](README.ru.md)

![Platform](https://img.shields.io/badge/platform-macOS%2026%2B-4E5B6E)
![Swift](https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-2024-000000?logo=rust&logoColor=white)
![License](https://img.shields.io/badge/license-Apache--2.0-2C6E49)
![Weights](https://img.shields.io/badge/model%20weights-CC--BY--NC--4.0-D4A24E)
![Status](https://img.shields.io/badge/status-alpha-9A3B3B)
![Release](https://img.shields.io/github/v/release/SnowCat6/radio-ker-o-sin?label=release&color=4E5B6E)
![Runtime](https://img.shields.io/badge/runtime-local--only-1F6F8B)

<img src="assets/screenshots/home-dark.png" width="380" alt="Main broadcast window of Radio KER-O-SIN">

</div>

---

Radio KER-O-SIN is a **generative local radio station** for macOS. It composes
songs with the YuE2 model **inside its own process** — no Python server, no separate
daemon, no child inference process, no cloud round-trip — and plays the result
as a continuous vertical broadcast with a library, listening history, ratings
and style filters. The interface is native SwiftUI, localized in Russian and
English.

The station can also broadcast to your network: an ICY MP3 stream, AAC, HLS, a
listener page that opens in any browser, and M3U / PLS / XSPF playlists for
ordinary radio apps. The stream is tapped after the effect chain, so it does not
depend on the station's volume or mute.

Everything that matters stays on the machine: lyrics, library, ratings, models
and generated audio. There is no account, no telemetry and no cloud API in the
runtime path.

**Support:** the project asks for access to models, not money — see
[Support the station](#support-the-station).

<p align="center">
  <a href="PLUGINS.md"><b>Radio Reviver — the station's voice as a plug-in: VST3 · AU · standalone &nbsp;→</b></a>
  <br>
  <sub>The same restoration stage the station airs through, now inside your DAW — macOS and Windows.</sub>
</p>

## What it does

| Area | What is inside |
|---|---|
| **Generation** | YuE2 GGUF in-process through `libyue_engine.a`; weights download inside the app with progress, cancel and resume |
| **Song editor** | Visual editor for poems, style cards, score/ABC, seeds and generation settings; per-song overrides |
| **Library** | SQLite index, instant cached start, FTS search, folder schedules, ratings, listening history |
| **Audio** | Playback with a live AU/VST3 effect chain and a shared Rust DSP for built-in filters |
| **Broadcast** | ICY MP3 · AAC · HLS · listener page · M3U / PLS / XSPF · Bonjour · Icecast YP and radio-browser |
| **Automation** | Loopback HTTP/JSON + MCP server with Bearer auth, job queue and a Now Playing card |
| **UI** | SwiftUI on macOS 26, RU / EN String Catalogs, light and dark, one vertical window |

## Gallery

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/home-light.png" alt="Light appearance"></td>
    <td width="33%"><img src="assets/screenshots/settings-dark.png" alt="Settings"></td>
    <td width="33%"><img src="assets/screenshots/history-dark.png" alt="Listening history"></td>
  </tr>
  <tr>
    <td align="center"><b>Light appearance</b></td>
    <td align="center"><b>Settings</b></td>
    <td align="center"><b>Listening history</b></td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshots/reviver-panel.png" width="700" alt="Built-in DSP panel Radio KER-O-SIN">
  <br>
  <b>Built-in DSP panel «Radio KER-O-SIN»</b> — the station's own restoration
  filter with lever switches, a rotary character control and a level ring.
</p>

All screenshots are captured from the running app by a UI test, not drawn as
mockups. They are refreshed whenever the interface changes. The DSP panel frame
is a render of the same view the plugin window shows.

## How it works

```mermaid
flowchart LR
    subgraph APP["Radio KER-O-SIN.app — one process"]
        G["YuE2 engine<br/>yue2.cpp · ggml · Metal"]
        D["Rust DSP<br/>built-in filters"]
        E["AU / VST3 chain"]
        Q["Index · queue · history · ratings"]
        T["Stream tap"]
        G --> D --> E --> Q
        E --> T
    end
    P["Poems + style tags<br/>your folders"] --> G
    W[("GGUF weights<br/>local disk")] --> G
    Q --> L["Local playback"]
    T --> S["ICY MP3 · AAC · HLS<br/>listener page · M3U/PLS/XSPF"]
    S --> R["Browser · radio apps"]
```

The engine is compiled from vendored source into the app; `ggml` runs on Metal
and Accelerate. Weights are read from disk and are **not** part of the
repository.

## Install

Requirements: a Mac with **macOS 26** or newer and **Apple Silicon**. Nothing has
to be compiled.

1. Download the installer from
   [**Releases**](https://github.com/SnowCat6/radio-ker-o-sin/releases/latest):
   `Radio-KER-O-SIN-0.2.0-alpha.dmg` (a copy also sits in `artifacts/macos/release/`).
2. Open the image and drag **Radio KER-O-SIN** into **Applications**.
3. The build is ad-hoc signed: on another Mac the first launch may ask for
   confirmation - right-click the app and choose **Open**. This is not a damaged file.
4. On first launch open **Settings -> Models** and download one backbone plus the
   VAE (about 4.3 GB). The app fetches them itself, with progress, cancel, resume
   and a free-space check.

Checksums and build facts sit next to the installer: `SHA256SUMS` and `RELEASE.md`.

### Model weights

Weights are **not** part of this repository and never will be. The app downloads
them from the model authors' files; the same files are listed here for anyone
who prefers to place them by hand.

Pick exactly one backbone plus the VAE — the default pair is about 4.3 GB.
Files belong in `~/Library/Application Support/Radio KER-O-SIN/models`
(`MODELS_DIR` overrides the location). Sizes are decimal gigabytes (1 GB =
10⁹ bytes), the same units the source repository reports.

| Artifact | Size | Direct download |
|---|---|---|
| Backbone Q8_0 — default | 3.81 GB | [YuE2-3B-Q8_0.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/YuE2-3B-Q8_0.gguf) |
| Backbone Q6_K | 2.94 GB | [YuE2-3B-Q6_K.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/YuE2-3B-Q6_K.gguf) |
| Backbone Q5_K_M | 2.62 GB | [YuE2-3B-Q5_K_M.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/YuE2-3B-Q5_K_M.gguf) |
| Backbone BF16 | 7.17 GB | [YuE2-3B-BF16.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/YuE2-3B-BF16.gguf) |
| VAE — required with any backbone | 0.53 GB | [YuE2-Vae-F32.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/YuE2-Vae-F32.gguf) |
| MERT v2 FullSong — optional, engine-only for now | 0.90 GB | [MERT-v2-FullSong-Q8_0.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/MERT-v2-FullSong-Q8_0.gguf) |
| SheetSage2 — optional | 0.11 GB | [SheetSage2-Q8_0.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/SheetSage2-Q8_0.gguf) |
| RealAudio tokenizer v4 — optional | 0.05 GB | [yue2-mothersuperior-realaudio-tokenizer-v4-Q8_0.gguf](https://huggingface.co/Serveurperso/YuE2-GGUF/resolve/main/yue2-mothersuperior-realaudio-tokenizer-v4-Q8_0.gguf) |

The weights are published by their own authors under **CC-BY-NC-4.0**
(non-commercial). This repository's Apache-2.0 licence covers the code only; see
[NOTICE](NOTICE).

## What is in this branch

The public branch ships the application and its description, not the source code:

```
.
├── README.md, README.ru.md   description of the app (English / Russian)
├── PLUGINS.md, PLUGINS.ru.md plug-in set: formats, panel and how every control works
├── assets/                   brand, icons and screenshots used on this page
├── artifacts/macos/release/  installer, SHA256SUMS and RELEASE.md
├── artifacts/plugins/        Radio Reviver archives for macOS and Windows
├── LICENSE                   Apache-2.0 for the code
└── NOTICE                    licences of the bundled third-party parts
```

The source code, build tooling and tests live in the private development trunk;
this branch receives new installers.

## Platform support

| Platform | Status |
|---|---|
| **macOS 26+** | Implemented: generation, playback, library, effects, broadcast |
| **iOS 18+** | Not released; generation runs on the Mac over the local API |
| **Android / Windows / Linux** | Not ported. The UI is SwiftUI and the engine build links Metal, MetalKit and Accelerate |

The macOS build is Apple Silicon only (`arm64`).

## What this branch does not contain

- **Source code and build tooling** - they live in the private trunk.
- **Song lyrics.** The working corpus is other people's writing and stays out of
  every public branch; the app reads the texts you choose yourself.
- **Model weights** - never committed here, in any form; the app downloads them
  from the authors' repository at runtime (CC-BY-NC-4.0).
- **Internal documentation** - plans, benchmarks and design specs.

## Status

`0.2.0-alpha`. The macOS app is used daily by the author for real listening and
generation. This branch ships installers built from the private trunk; the source
code is not published here.

## Contributing

Issues are welcome: say what you did, what you expected and what happened, and add
your macOS version and the release named in `RELEASE.md`. Code changes are made in
the private development trunk; this branch receives new installers only.

## Support the station

This project asks for access, not money. Generation and testing need a lot of
compute and strong models: if you have a spare **API key** for a music-generation,
language or speech-synthesis service, write to **snowcat6@gmail.com** — we will
agree on a safe way to hand it over. Use a dedicated key with a spending cap and
revocation; never send account passwords. Keys are used for development and
testing only, are never committed and are never published.

## Contributors

**SnowCat** — author, design, implementation and maintenance.

All versions and screenshots on this page come from the same codebase the author
runs daily; there is no separate "demo" build.

## License and acknowledgments

The source code of this repository is licensed under **Apache-2.0**. Model
weights are **CC-BY-NC-4.0** and are not included; generated music is subject to
the weights' licence and to the rights in the input lyrics. See [LICENSE](LICENSE)
and [NOTICE](NOTICE).

| Project | Role | Licence |
|---|---|---|
| [yue2.cpp](https://github.com/ServeurpersoCom/yue2.cpp) — Serveurperso | the C++/ggml port of YuE2 that this app embeds | MIT |
| [ggml](https://github.com/ggml-org/ggml) | tensor library inside yue2.cpp | MIT |
| [VST3 SDK](https://github.com/steinbergmedia/vst3sdk) — Steinberg | VST3 hosting | MIT |
| [YuE2-GGUF](https://huggingface.co/Serveurperso/YuE2-GGUF) | quantized YuE2 weights, downloaded by the app | CC-BY-NC-4.0 |
| YuE research model — Multi-modal Art Understanding group | the model architecture behind YuE2 | see the model authors' terms |
