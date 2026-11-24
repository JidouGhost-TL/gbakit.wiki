# GBA Audio Engines & Standalone Rust Synth Crates

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Architecture](Architecture)** · **[Common Data Formats](Common-Data-Formats)**

`gbakit` (`gba-sound`) provides automatic engine detection, sample/sequence extraction, and SoundFont 2 (`.sf2`) compilation across **all 13 major Game Boy Advance sound engines**, backed by **13 / 13 published** zero-dependency, `#![no_std]`, `#![deny(unsafe_code)]`, hardened standalone Rust synthesizer crates on crates.io and GitHub, each verified byte-for-byte against real `libmgba` ARM7TDMI golden output.

---

## 1. Supported GBA Sound Engines (13 / 13 Engines)

| # | Engine | Architecture / Revisions | Corpus Coverage | `gbakit` Capabilities |
| ---: | --- | --- | --- | --- |
| 1 | **Nintendo M4A / Sappy** | **6 ARM mixer variants:** `Standard`, `PokemonGen3` (4-bit quadratic DPCM + reverse playback), `Mono`, `EarlyV1Stereo`, `EarlyV1Mono`, `MetroidRd1` | **~1,666 ROMs** | Engine scan, song table & track bytecode parsing, Standard MIDI (`.mid`) export, 16-bit WAV sample export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`m4a`) |
| 2 | **Shin'en GAX** | **3 versions:** `v1.99d` (signed 8-bit PCM), `v3.01` / `v3.05` (unsigned 8-bit PCM) | **~170+ ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`gax`) |
| 3 | **Factor 5 MusyX** | Sample pools, ADSR/macro synth, multi-voice mixer | **~100+ ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`musyx`) |
| 4 | **Krawall** | **3 ARM mixer revisions:** `EarlyLsr2`, `MidSignedUnpack`, `Standard` | **129 ROMs** | Soundpool scan, MOD / S3M tracker export, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`krawall`) |
| 5 | **Konami KCE / RelocBank32** | **6 ARM7TDMI mixer revisions:** KCEH + 151 cross-studio 32-byte soundbanks + 5 KCEJ generations | **216 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`konami-kce`) |
| 6 | **Rareware GBA** | **4 ARM revisions** incl. *Banjo-Pilot* `-1` carry bleed | **26 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`rare-audio`) |
| 7 | **Logik State GBAModPlay** | **6 ARM revisions** incl. `GBAMOD1.` & high-nibble-first 4-bit IMA ADPCM | **60 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`logik-state`) |
| 8 | **Southpaw GBA** | **5 ARM/Thumb revisions** incl. 5-frame echo mixer | **20 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM/Thumb mixer (`southpaw-audio`) |
| 9 | **Nintendo R&D1 "Kaede"** | **2 ARM revisions:** *WarioWare* 512-byte LUT & *Rhythm Tengoku* 1,024-byte LUT — verbatim `.mid` (SMF) + PCM8 | **12 ROMs** | Verbatim `.mid` extraction, soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`rd1-kaede`) |
| 10 | **Paragon 5 GBASS** | **2 ARM revisions:** GBASS v1 & v2 UNDEFINED-mode + 50% stereo crossfeed | **17 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`paragon5`) |
| 11 | **Nintendo EAD SMA** | **2 ARM revisions:** *Super Mario Advance 2–4* + *The Legend of Zelda: A Link to the Past* | **35 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`ead-sma`) |
| 12 | **Engine Software (EIRE v2.0)** | **2 ARM revisions:** Bob Koon EIRE v2.0 | **65 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`engine-sw-audio`) |
| 13 | **Cosmigo Sonix** | **3 ARM revisions** | **14 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`cosmigo-sonix`) |

---

## 2. Standalone Byte-Exact Rust Synth Crates (13 / 13 Published)

All **13 / 13** major GBA audio engines have standalone **zero-dependency**, **`#![no_std]`**, **`#![deny(unsafe_code)]`** hardened Rust synthesizer crates published on both **crates.io** and **GitHub**, verified byte-for-byte against real `libmgba` ARM7TDMI golden output:

| # | Crate | Version | Links | ARM7TDMI Golden Verification | Revisions & Scope |
| ---: | --- | --- | --- | --- | --- |
| 1 | `m4a` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/m4a-rs) · [crates.io](https://crates.io/crates/m4a) | **7,424 / 7,424 exact ARM golden bytes** | Nintendo M4A/Sappy — 6 ARM variants (`Standard`, `PokemonGen3` [4-bit quadratic DPCM + reverse], `Mono`, `EarlyV1Stereo`, `EarlyV1Mono`, `MetroidRd1`), ~1,666 ROMs |
| 2 | `gax` | `0.1.2` | [GitHub](https://github.com/JidouGhost-TL/gax-rs) · [crates.io](https://crates.io/crates/gax) | **1,792 / 1,792 exact ARM golden bytes** | Shin'en GAX — 3 versions (`v1.99d` signed PCM, `v3.01` / `v3.05` unsigned PCM), ~170+ ROMs |
| 3 | `musyx` | `0.1.2` | [GitHub](https://github.com/JidouGhost-TL/musyx-rs) · [crates.io](https://crates.io/crates/musyx) | **100% byte-exact ARM goldens** | Factor 5 MusyX — GBA mixer & DSP, ~100+ ROMs |
| 4 | `krawall` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/krawall-rs) · [crates.io](https://crates.io/crates/krawall) | **3,072 / 3,072 exact ARM golden bytes** | Krawall — 3 revisions (`EarlyLsr2`, `MidSignedUnpack`, `Standard`), 129 ROMs |
| 5 | `konami-kce` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/konami-kce-rs) · [crates.io](https://crates.io/crates/konami-kce) | **1,920 / 1,920 exact ARM golden bytes** | Konami KCE / RelocBank32 — 6 revisions (KCEH + 5 KCEJ generations), 216 ROMs |
| 6 | `rare-audio` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/rare-audio-rs) · [crates.io](https://crates.io/crates/rare-audio) | **2,688 / 2,688 exact ARM golden bytes** | Rareware GBA — 4 ARM revisions incl. *Banjo-Pilot* `-1` carry bleed, 26 ROMs |
| 7 | `logik-state` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/logik-state-rs) · [crates.io](https://crates.io/crates/logik-state) | **1,856 / 1,856 exact ARM golden bytes** | Logik State GBAModPlay — 6 ARM revisions incl. `GBAMOD1.` & high-nibble-first 4-bit IMA ADPCM, 60 ROMs |
| 8 | `southpaw-audio` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/southpaw-audio-rs) · [crates.io](https://crates.io/crates/southpaw-audio) | **2,976 / 2,976 exact ARM golden bytes** | Southpaw GBA — 5 ARM/Thumb revisions incl. 5-frame echo mixer, 20 ROMs |
| 9 | `rd1-kaede` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/rd1-kaede-rs) · [crates.io](https://crates.io/crates/rd1-kaede) | **2,368 / 2,368 exact ARM golden bytes** | Nintendo R&D1 "Kaede" — 2 ARM revisions (*WarioWare* 512-byte LUT & *Rhythm Tengoku* 1,024-byte LUT), 12 ROMs |
| 10 | `paragon5` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/paragon5-rs) · [crates.io](https://crates.io/crates/paragon5) | **1,024 / 1,024 exact ARM golden bytes** | Paragon 5 GBASS — 2 ARM revisions (GBASS v1 & v2 UNDEFINED-mode + 50% stereo crossfeed), 17 ROMs |
| 11 | `ead-sma` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/ead-sma-rs) · [crates.io](https://crates.io/crates/ead-sma) | **1,352 / 1,352 exact ARM golden bytes** | Nintendo EAD SMA — 2 ARM revisions (*SMA 2–4* + *Zelda: ALttP*), 35 ROMs |
| 12 | `engine-sw-audio` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/engine-sw-audio-rs) · [crates.io](https://crates.io/crates/engine-sw-audio) | **1,728 / 1,728 exact ARM golden bytes** | Engine Software (Bob Koon EIRE v2.0) — 2 ARM revisions, 65 ROMs |
| 13 | `cosmigo-sonix` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/sonix-rs) · [crates.io](https://crates.io/crates/cosmigo-sonix) | **2,688 / 2,688 exact ARM golden bytes** | Cosmigo Sonix — 3 ARM revisions, 14 ROMs |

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

*Updated 2026-11-24 21:43 UTC*
