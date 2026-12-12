<!-- Plug-in set. Author: SnowCat. Media paths are relative. -->

<div align="center">

<img src="assets/brand/banner-1280x320.png" width="100%" alt="Radio KER-O-SIN">

**Radio Reviver — the station's voice as a plug-in.**

[English](PLUGINS.md) · [Русский](PLUGINS.ru.md) · [← Back to the station](README.md)

![VST3](https://img.shields.io/badge/VST3-3.8%2B-4E5B6E)
![AU](https://img.shields.io/badge/AUv2-Audio%20Unit-4E5B6E)
![Standalone](https://img.shields.io/badge/standalone-app-1F6F8B)
![macOS](https://img.shields.io/badge/macOS%2026%2B-Apple%20Silicon-000000?logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D4?logo=windows&logoColor=white)
![Rust](https://img.shields.io/badge/DSP-Rust%202024-CE422B?logo=rust&logoColor=white)
![License](https://img.shields.io/badge/license-Apache--2.0-2C6E49)

<img src="assets/screenshots/reviver-panel.png" width="760" alt="Radio Reviver panel with the character knob, lever switches and level ring">

</div>

---

Every song that goes on air in **Radio KER-O-SIN** passes through the station's
own restoration stage: the one that takes a finished mix and gives it the
character of a warm broadcast receiver. **Radio Reviver** is that exact stage,
packaged as a normal plug-in: VST3 and AUv2 on macOS, VST3 on Windows, plus a
standalone app on both. The DSP is the same Rust crate the station plays
through — not a re-recording, not an emulation of it.

The plug-in is self-contained: no installer, no daemon, no external runtime.
The macOS builds link only system frameworks, the Windows builds depend only on
system DLLs. Copy the bundle into the plug-in folder and the host sees a
restoration processor with a front panel.

## The panel

The front panel is a drawing of an old broadcast receiver, and every control on
it is real:

| Control | What it does |
|---|---|
| **Character knob** (0.0 – 10.0) | Morphs between two complete voices. `0` is a small AM receiver: band-limited, tinny peaks, dense 3.2:1 compression. `10` is clean hi-fi: high-pass at 24 Hz, low shelf, mono bass, air shelf, sparkle and gentle 1.3 – 2.1:1 compression. Everything in between is an equal-power crossfade with loudness make-up, so the level stays put while the voice changes. |
| **TONE SHADES levers** | Six vintage switches, described below. Each lever tilts forward when it is on and the word next to it lights amber. |
| **Level ring** | A full circle around the knob, starting at 6 o'clock and running clockwise. It shows linear output peak — not RMS — with an instant attack and a slow 0.06-per-frame release at 30 Hz. What the ring shows is what has already left the device. |
| **ON AIR lamp** | The amber bulb in the header breathes with the program material (peak-weighted, 0.28 attack / 0.07 release). It keeps working while the chain row is bypassed, so the panel never looks dead. |
| **RU / EN lever** | In the footer plate, between the format lines. Click anywhere in the plate to switch the panel language. English is the default; the choice is remembered per device, never touches the audio. |

## What the levers do

| Lever | Sound | Inside |
|---|---|---|
| **WARMTH** | Adds weight and a soft edge, the way tubes do | Asymmetric saturation on a 4× oversampled signal: even harmonics grow with level, the waveform leans on one side |
| **HISS** | The gentle noise floor and rare ticks of a receiver | Band-limited noise plus sparse crackle. The noise ceiling is deliberately modest (a third below the first version) — it decorates, not masks |
| **NARROW BAND** | Turns the voice into a cheap pocket radio | A tighter band limit around 250 Hz – 3.2 kHz instead of the wide 22 Hz – 19 kHz |
| **AIR** | Opens the top, a studio sheen | High shelf plus a mild high-frequency exciter |
| **WOW** | Slow pitch drift of a tired tape transport | Wow & flutter on a 64-sample base delay line, fixed so latency never changes when you toggle it |
| **COMPRESSOR** | Every song sounds equally loud — quieter ones come up, loud ones are tamed | Broadcast AGC, see below |

### The compressor, honestly

The compressor is not a limiter glued to the output. It is the same loudness
controller the station runs, built on **ITU-R BS.1770 / EBU R128**:

- K-weighted energy in a **3-second** window (short-term, not 400 ms momentary);
  coefficients are recalculated for the real sample rate;
- absolute gate at **−70 LUFS** — in silence the gain is not updated, so noise is
  never inflated;
- gain moves up in **300 ms** and down in **2 s**, inside a **±18 dB** limit;
- a **3-second warm-up** after start or a full pause: the leveler stays off until
  the window holds real material, so the first notes are not slammed and the
  hiss is not pumped up;
- a **silence gate** sits before it: below **−80 dBFS** the DSP is not called at
  all, the signal fades out in 30 ms and fades back in 10 ms. Hiss, crackle, AGC
  and wow freeze with their state — a pause is exactly silent, and the host's
  "stopped" hint only shortens the hold, never mutes a live input.

The peak ceiling is kept by a look-ahead limiter at the end of the chain, so
"bring the quiet song up" never turns into clipping.

## Signal path

```mermaid
flowchart LR
    IN([in]) --> DC[DC block]
    DC --> GATE[gate / expander]
    GATE --> DE[de-esser · LR4 split at 5 kHz]
    DE --> BL[band limit<br/>250 Hz–3.2 kHz → 22 Hz–19 kHz]
    BL --> R[radio branch<br/>tinny peaks · 3.2:1]
    BL --> H[hi-fi branch<br/>HP 24 Hz · mono bass · air · 1.3–2.1:1]
    R --> X[equal-power crossfade<br/>+ loudness make-up]
    H --> X
    X --> SAT[4× oversampled<br/>asymmetric saturation]
    SAT --> HISS[band-limited hiss<br/>+ sparse crackle]
    HISS --> WOW[wow / flutter<br/>64-sample base]
    WOW --> LIM[look-ahead limiter]
    LIM --> OUT([out])
```

All buffers are allocated in `prepare()`; the processing step does not allocate,
lock or touch the disk. Latency is constant and reported to the host:
`oversampler + 32 (limiter look-ahead) + 64 (wow line)` — 120 samples at 4×.

## Meter and latency

The ring must show the moment you hear, so the plug-in asks the host for the
presentation latency (VST3 `IAudioPresentationLatency`, AUv2
`kAudioUnitProperty_PresentationLatency`). When the host reports nothing, the
fallback is the greater of one processed block and the device's output path —
buffer + safety offset + first stream latency. The Bluetooth codec delay is
deliberately excluded: the ring shows what the device has already output, not how
long the radio link takes to reach your ears.

At 30 UI frames per second a single sample would skip two of every three audio
blocks, so each frame aggregates the peak of every block that became audible
since the previous frame. Short transients land on the ring exactly once.

## Presets

| Preset | Character | Warmth | Hiss | Narrow | Air | Wow | Compressor |
|---|---|---|---|---|---|---|---|
| **Radio** | 0.0 — small receiver | on | on | on | off | on | off |
| **Halfway** | 0.5 — both worlds | on | off | off | on | off | off |
| **Studio** | 1.0 — clean hi-fi | off | off | off | on | off | on |
| **Station** | 0.35 — the station's default voice | on | off | off | on | off | off |

The station itself airs with **Station**: warmth and air on, a narrow character
knob, the rest off.

## Formats and installation

<p align="center">
  <a href="https://github.com/SnowCat6/radio-ker-o-sin/releases/latest"><b>Download the plug-ins — macOS and Windows &nbsp;→</b></a>
  <br>
  <sub>Attached to the latest release of the station: signed bundles, no installer, no daemon.</sub>
</p>

| Platform | Formats | Where it goes |
|---|---|---|
| **macOS 26+, Apple Silicon** | VST3 · AUv2 · standalone | `~/Library/Audio/Plug-Ins/VST3/RadioReviver.vst3`, `~/Library/Audio/Plug-Ins/Components/RadioReviver.component`, or run the app |
| **Windows 10/11 x64** | VST3 · standalone | `C:\Program Files\Common Files\VST3\RadioReviver.vst3`, or run `RadioReviver.exe` |

The macOS AU is registered under the name **Radio KER-O-SIN: Radio Reviver**,
manufacturer **VPro**, subtype **Rvrv** — `auval -v aufx Rvrv VPro` reports it.
In host menus both formats sit under **Restoration**, the same category as the
station's built-in filter.

Notes that save time:

- The builds are ad-hoc signed. On another Mac the first launch of the
  standalone may ask for confirmation — right-click and **Open**.
- A DAW keeps an already loaded AU in memory. After replacing the plug-in,
  restart the DAW or remove and re-add the AU; otherwise the old binary keeps
  playing, which looks like "the new build changes nothing".
- Parameter state is stored by the host in the project (VST3 chunk / AU
  `ClassInfo`). The standalone keeps a human-readable `state.txt` — a text file
  you can read, edit and version; old binary states are imported once.

## What it is checked against

| Gate | Result |
|---|---|
| Block/parameter tests (`ctest`) | 11 / 11 on macOS **and** on Windows (MSVC) |
| Steinberg VST3 validator | 47 tests, 0 failures |
| `auval -v aufx Rvrv VPro` | AU VALIDATION SUCCEEDED |
| Real AudioToolbox run | Pause from start = exact zero, sound = 0.46, post-stop tail = exact zero, restore of saved state confirmed |
| Autonomy | `otool -L` / `dumpbin /dependents` — system libraries only |
| Panel frames | Rendered from the same view the window shows; EN and RU frames both verified |

## Licence and third parties

The plug-in is part of Radio KER-O-SIN and is licensed under **Apache-2.0**.
Bundled third-party parts keep their own licences: VST3 SDK (MIT, Steinberg
Media Technologies), AudioUnitSDK (Apache-2.0, Apple), miniaudio (public
domain / MIT-0). The DSP itself is the station's own Rust crate.

<div align="center">

[English](PLUGINS.md) · [Русский](PLUGINS.ru.md) · [← Back to the station](README.md)

</div>
