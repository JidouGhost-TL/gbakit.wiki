# GBA Audio Engines & Standalone Rust Synth Crates

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Architecture](Architecture)** · **[Common Data Formats](Common-Data-Formats)**

`gbakit` (`gba-sound`) provides automatic engine detection, sample/sequence extraction, and SoundFont 2 (`.sf2`) compilation across **10 distinct Game Boy Advance sound engines**, backed by zero-dependency, `#![no_std]`, `#![deny(unsafe_code)]` standalone Rust synthesizer crates verified byte-for-byte against ARM7TDMI golden output captured in mGBA.

---

## 1. Supported GBA Sound Engines (10 Engines)

| # | Engine | Architecture / Variants | Corpus Coverage | `gbakit` Capabilities |
| ---: | --- | --- | --- | --- |
| 1 | **Nintendo M4A / Sappy** | **6 ARM mixer variants:** `Standard`, `PokemonGen3` (4-bit quadratic DPCM + reverse playback), `Mono`, `EarlyV1Stereo`, `EarlyV1Mono`, `MetroidRd1` | Dominant Nintendo SDK engine across retail GBA titles | Engine scan, song table & track bytecode parsing, Standard MIDI (`.mid`) export, 16-bit WAV sample export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`m4a`) |
| 2 | **Shin'en GAX** | `v1.99d` (signed 8-bit PCM), `v3.01` / `v3.05` (unsigned 8-bit PCM) | Shin'en Multimedia & licensed titles | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`gax`) |
| 3 | **Factor 5 MusyX** | Sample pools, ADSR/macro synth, multi-voice mixer | Factor 5 & licensed titles | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`musyx`) |
| 4 | **Krawall** | **3 ARM mixer revisions:** `EarlyLsr2`, `MidSignedUnpack`, `Standard` | **129 titles** | Soundpool scan, MOD / S3M tracker export, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`krawall`) |
| 5 | **Konami KCE / RelocBank32** | KCEH + **151 cross-studio 32-byte soundbanks** + **5 KCEJ generations** (6 ARM7TDMI mixer revisions) | **216 titles** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`konami-kce`) |
| 6 | **Rareware GBA MIDI Synth** | Custom Rareware sample bank & MIDI sequencer | **18 titles** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation |
| 7 | **Logik State GBAModPlay** | **v2 / v3** tracker + **4-bit IMA ADPCM** sample decoding | **58 titles** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation |
| 8 | **Nintendo R&D1 "Kaede"** | *WarioWare* audio driver — **verbatim `.mid` (SMF)** + PCM8 sample pools | **18 titles** | Verbatim `.mid` extraction, soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation |
| 9 | **Paragon 5 Tracker** | Compact pattern-based tracker & PCM sample pool | **16 titles** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation |
| 10 | **Southpaw** | Custom GBA sample & sequence driver | **20 titles** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation |

---

## 2. Standalone Byte-Exact Rust Synth Crates

Every published synth crate below is **zero-dependency**, **`#![no_std]`**, and **`#![deny(unsafe_code)]`**, verified against real ARM7TDMI mixer output captured frame-by-frame in headless mGBA:

| Crate | Version | Repository | ARM7TDMI Golden Verification | Variants / Scope |
| --- | --- | --- | --- | --- |
| `gax` | `v0.1.1` | [JidouGhost-TL/gax-rs](https://github.com/JidouGhost-TL/gax-rs) | **1,792 / 1,792 exact ARM golden bytes** | 3 GAX versions (`v1.99d` signed PCM, `v3.01` / `v3.05` unsigned PCM) |
| `musyx` | `v0.1.1` | [JidouGhost-TL/musyx-rs](https://github.com/JidouGhost-TL/musyx-rs) | **100% byte-exact ARM goldens** | Factor 5 MusyX GBA mixer & DSP |
| `m4a` | `v0.1.0` | [JidouGhost-TL/m4a-rs](https://github.com/JidouGhost-TL/m4a-rs) | **7,424 / 7,424 exact ARM golden bytes** | 6 ARM mixer variants (`Standard`, `PokemonGen3` [4-bit quadratic DPCM + reverse], `Mono`, `EarlyV1Stereo`, `EarlyV1Mono`, `MetroidRd1`) |
| `krawall` | `v0.1.0` | [JidouGhost-TL/krawall-rs](https://github.com/JidouGhost-TL/krawall-rs) | **3,072 / 3,072 exact ARM golden bytes** | 3 ARM mixer revisions (`EarlyLsr2`, `MidSignedUnpack`, `Standard`) across 129 titles |
| `konami-kce` | `v0.1.0` | [JidouGhost-TL/konami-kce-rs](https://github.com/JidouGhost-TL/konami-kce-rs) | **1,920 / 1,920 exact ARM golden bytes** | 6 ARM7TDMI mixer revisions (KCEH + 5 KCEJ generations) across 216 ROMs |

---

## 3. CLI Usage (`gbakit audio`)

```sh
# 1. Auto-detect the GBA sound engine and inspect songs / soundpools:
gbakit audio scan path/to/game.gba [--json]

# 2. Export sequences (MIDI / MOD / S3M) and 16-bit WAV samples:
gbakit audio export path/to/game.gba -o out_audio/ [--song <id>]

# 3. Compile a ready-to-play SoundFont 2 (.sf2) bank from any supported engine:
gbakit audio soundfont path/to/game.gba -o game.sf2 [--json]

# 4. Low-level DirectSound WaveData PCM extraction or m4a song header dump:
gbakit sound wav path/to/game.gba --offset 0x45678 -o sample.wav
gbakit sound m4a path/to/game.gba --song-header 0x123400
```

*Updated 2026-11-24 00:26 UTC*
