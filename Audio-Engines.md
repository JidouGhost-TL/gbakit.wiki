# GBA Audio Engines & Standalone Rust Synth Crates

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Architecture](Architecture)** · **[Common Data Formats](Common-Data-Formats)**

`gbakit` (`gba-sound`) provides automatic engine detection, multi-engine scanning (`detect_sound_engines()`), sample/sequence extraction, and SoundFont 2 (`.sf2`) compilation across **all 21 shipped Game Boy Advance sound engines**, covering **1,535 / 1,641 GBA-audio-capable ROMs (93.54% synth-capable coverage, 0.00% FP)** including **100+ multi-engine / multi-cart ROMs**. Each engine is backed by a published zero-dependency, `#![no_std]`, `#![deny(unsafe_code)]` standalone Rust synthesizer crate on `crates.io` and GitHub (**21 / 21 synth crates**, part of **23 standalone clean-room GBA crates** alongside `gba-ereader` and `mobiclip`), verified byte-for-byte against real `libmgba` ARM7TDMI golden output.

---

## 1. Supported GBA Sound Engines (21 / 21 Engines)

| # | Engine | Architecture / Revisions | Canonical Corpus (n = 1,706) | `gbakit` Capabilities |
| ---: | --- | --- | ---: | --- |
| 1 | **Nintendo M4A / Sappy** | **6 ARM mixer variants:** `Standard`, `PokemonGen3` (4-bit quadratic DPCM + reverse playback), `Mono`, `EarlyV1Stereo`, `EarlyV1Mono`, `MetroidRd1` + Dynamic-`MPlayStart` fallback | **871 ROMs** | Engine scan, song table & track bytecode parsing, Standard MIDI (`.mid`) export, 16-bit WAV sample export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`m4a`) |
| 2 | **Shin'en GAX** | **3 versions:** `v1.99d` (signed 8-bit PCM), `v3.01` / `v3.05` (unsigned 8-bit PCM) + ARM7TDMI mixer binary signatures (100% recall + 14 multi-cart detections) | **182 ROMs** | Soundpool scan, ARM7TDMI mixer fallback, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`gax`) |
| 3 | **Factor 5 MusyX** | Sample pools, ADSR/macro synth, multi-voice mixer + dual-kernel ARM7TDMI mixer fallback (incl. 81/81 `RelocBank32` stripped builds) | **108 ROMs** | Soundpool scan, ARM7TDMI mixer fallback, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`musyx`) |
| 4 | **Krawall** | **3 ARM mixer revisions:** `EarlyLsr2`, `MidSignedUnpack`, `Standard` | **95 ROMs** | Soundpool scan, MOD / S3M tracker export, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`krawall`) |
| 5 | **Engine Software (EIRE)** | **Stereo EIRE v1.x** (ARM mixer + tag+bank detection), **Bob Koon EIRE v2.0**, & **Mono DirectSound A EIRE** (`Mono16Ch`/`Mono8Ch`) | **74 ROMs** | Soundpool scan, EIRE v1.x/v2.0/Mono ARM fallback, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`engine-sw-audio`) |
| 6 | **Konami KCE** | **5 Konami KCEJ ARM7TDMI mixer generations** (stripped MusyX `RelocBank32` cleanly routed to MusyX) | **29 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`konami-kce`) |
| 7 | **Natsume Hybrid PSG+PCM** | Hybrid DMG PSG + DirectSound PCM dual-pipeline engine (**30 total** incl. 2 dual-engine GAX+Natsume multicarts) | **28 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, dual-pipeline synth (`natsume-audio`) |
| 8 | **Logik State GBAModPlay** | **6 ARM revisions** incl. `GBAMOD1.` & high-nibble-first 4-bit IMA ADPCM | **25 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`logik-state`) |
| 9 | **Michael Delaney / Allister Brimble Stereo** | 4 DMG PSG + 8 signed 8-bit PCM Stereo DirectSound channels (**18 total** incl. dual-engine multicarts) | **17 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2.04 (`.sf2`) compilation, software synth (`delaney-gba`) |
| 10 | **Full Fat DirectSound** | **2 Mono DirectSound revisions:** `RevA` (`16,780,000 Hz` Timer 0) & `RevB` (`16,777,216 Hz` Timer 0) | **16 ROMs** | Soundpool scan, sequence decoder, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, software synth (`fullfat-audio`) |
| 11 | **Southpaw GBA** | **5 ARM/Thumb revisions** incl. 5-frame echo mixer | **12 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM/Thumb mixer (`southpaw-audio`) |
| 12 | **Hudson / Red / Rocket Games JP** | 6-channel hybrid (4 DMG PSG + 2 manual 32-byte FIFO DirectSound A/B channels) | **12 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, hardware-accurate mixer (`hudson-jp-audio`) |
| 13 | **Paragon 5 GBASS** | **2 ARM revisions:** GBASS v1 & v2 UNDEFINED-mode + 50% stereo crossfeed | **9 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`paragon5`) |
| 14 | **Skyworks Hybrid PSG+PCM** | Dual-FIFO 10.5 kHz hybrid (`FIFO_A` music PCM + `FIFO_B` 2-ch SFX PCM + 4× DMG PSG; `Rev1` 6-ch / `Rev2` 8-ch; **11 total** incl. 2 dual-engine) | **9 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2.04 (`.sf2`) compilation, hardware-accurate mixer (`skyworks-hybrid`) |
| 15 | **Webfoot Stereo DirectSound** | True stereo DirectSound (`DMA1→FIFO_A` L + `DMA2→FIFO_B` R @ `15,978 Hz`), 15-ch IT-style tracker + 16 SFX (`RevA`/`RevB`, multi-cart aware) | **9 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2.04 (`.sf2`) compilation, stereo tracker synth (`webfoot-audio`) |
| 16 | **Rareware GBA** | **4 ARM revisions** incl. *Banjo-Pilot* `-1` carry bleed | **8 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`rare-audio`) |
| 17 | **Skyworks 4-Ch Streaming PCM** | 4-channel DirectSound A streaming PCM mixer (`RevA` `8,001 Hz` / `RevB` `11,030 Hz`), static Thumb caller + literal-pool clip tracer | **6 ROMs** | Clip scan, 16-bit WAV export, SoundFont 2.04 (`.sf2`) compilation, streaming PCM mixer (`skyworks-pcm-stream`) |
| 18 | **Nintendo EAD SMA** | **2 ARM revisions:** *Super Mario Advance 2–4* + *The Legend of Zelda: A Link to the Past* | **3 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`ead-sma`) |
| 19 | **Cosmigo Sonix** | **3 ARM revisions** + verbatim `MThd` MIDI extraction | **3 ROMs** | Verbatim `.mid` export, soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`cosmigo-sonix`) |
| 20 | **Nintendo R&D1 "Kaede"** | **2 ARM revisions:** *WarioWare* 512-byte LUT & *Rhythm Tengoku* 1,024-byte LUT — verbatim `.mid` (SMF) + PCM8 | **3 ROMs** | Verbatim `.mid` extraction, soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, byte-exact ARM mixer (`rd1-kaede`) |
| 21 | **Torus Games Stereo DirectSound** | **3 revisions** (`Rev0`/`Rev1`/`Rev2`), `MUSC` + timer-table DirectSound music & SFX pools (`+21.05 MiB`) | **20 ROMs** | Soundpool scan, 16-bit WAV export, SoundFont 2 (`.sf2`) compilation, stereo DirectSound synth (`torus-gba-audio`) |

> **Coverage Summary:** **1,535 / 1,641** GBA-audio-capable ROMs detected (**93.54%** synth-capable coverage, excluding 65 non-synth / emulated-hardware titles) with **0.00% FP**, **0 panics**, and **100+ multi-engine / multi-cart ROMs** mapped via `detect_sound_engines()`.

---

## 2. Standalone Byte-Exact Rust Synth Crates (21 / 21 Published · 23 Total Standalone GBA Crates)

All **21 / 21** shipped GBA audio engines have standalone **zero-dependency**, **`#![no_std]`**, **`#![deny(unsafe_code)]`** hardened Rust synthesizer crates published on both **crates.io** and **GitHub**, verified byte-for-byte against real `libmgba` ARM7TDMI golden output. Together with [`gba-ereader`](https://crates.io/crates/gba-ereader) (`0.1.0`) and [`mobiclip`](https://crates.io/crates/mobiclip) (`0.1.0`), `gbakit` is backed by **23 standalone clean-room GBA crates** on `crates.io`:

| # | Crate | Version | Links | ARM7TDMI Golden Verification | Revisions & Scope |
| ---: | --- | --- | --- | --- | --- |
| 1 | `m4a` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/m4a-rs) · [crates.io](https://crates.io/crates/m4a) | **7,424 / 7,424 exact ARM golden bytes** | Nintendo M4A/Sappy — 6 ARM variants (`Standard`, `PokemonGen3` [4-bit quadratic DPCM + reverse], `Mono`, `EarlyV1Stereo`, `EarlyV1Mono`, `MetroidRd1`) + Dynamic-`MPlayStart`, 871 canonical ROMs |
| 2 | `gax` | `0.1.3` | [GitHub](https://github.com/JidouGhost-TL/gax-rs) · [crates.io](https://crates.io/crates/gax) | **1,792 / 1,792 exact ARM golden bytes** | Shin'en GAX — 3 versions (`v1.99d` signed PCM, `v3.01` / `v3.05` unsigned PCM) + ARM7TDMI mixer binary signatures, 182 canonical ROMs |
| 3 | `musyx` | `0.1.3` | [GitHub](https://github.com/JidouGhost-TL/musyx-rs) · [crates.io](https://crates.io/crates/musyx) | **100% byte-exact ARM goldens** | Factor 5 MusyX — GBA mixer & DSP + dual-kernel ARM7TDMI mixer signature (incl. 81 `RelocBank32` builds), 108 canonical ROMs |
| 4 | `krawall` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/krawall-rs) · [crates.io](https://crates.io/crates/krawall) | **3,072 / 3,072 exact ARM golden bytes** | Krawall — 3 revisions (`EarlyLsr2`, `MidSignedUnpack`, `Standard`), 95 canonical ROMs |
| 5 | `konami-kce` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/konami-kce-rs) · [crates.io](https://crates.io/crates/konami-kce) | **1,920 / 1,920 exact ARM golden bytes** | Konami KCE — 5 KCEJ ARM7TDMI mixer generations, 29 canonical ROMs |
| 6 | `rare-audio` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/rare-audio-rs) · [crates.io](https://crates.io/crates/rare-audio) | **2,688 / 2,688 exact ARM golden bytes** | Rareware GBA — 4 ARM revisions incl. *Banjo-Pilot* `-1` carry bleed, 8 canonical ROMs |
| 7 | `logik-state` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/logik-state-rs) · [crates.io](https://crates.io/crates/logik-state) | **1,856 / 1,856 exact ARM golden bytes** | Logik State GBAModPlay — 6 ARM revisions incl. `GBAMOD1.` & high-nibble-first 4-bit IMA ADPCM, 25 canonical ROMs |
| 8 | `southpaw-audio` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/southpaw-audio-rs) · [crates.io](https://crates.io/crates/southpaw-audio) | **2,976 / 2,976 exact ARM golden bytes** | Southpaw GBA — 5 ARM/Thumb revisions incl. 5-frame echo mixer, 12 canonical ROMs |
| 9 | `rd1-kaede` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/rd1-kaede-rs) · [crates.io](https://crates.io/crates/rd1-kaede) | **2,368 / 2,368 exact ARM golden bytes** | Nintendo R&D1 "Kaede" — 2 ARM revisions (*WarioWare* 512-byte LUT & *Rhythm Tengoku* 1,024-byte LUT), 3 canonical ROMs |
| 10 | `paragon5` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/paragon5-rs) · [crates.io](https://crates.io/crates/paragon5) | **1,024 / 1,024 exact ARM golden bytes** | Paragon 5 GBASS — 2 ARM revisions (GBASS v1 & v2 UNDEFINED-mode + 50% stereo crossfeed), 9 canonical ROMs |
| 11 | `ead-sma` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/ead-sma-rs) · [crates.io](https://crates.io/crates/ead-sma) | **1,352 / 1,352 exact ARM golden bytes** | Nintendo EAD SMA — 2 ARM revisions (*SMA 2–4* + *Zelda: ALttP*), 3 canonical ROMs |
| 12 | `engine-sw-audio` | `0.1.1` | [GitHub](https://github.com/JidouGhost-TL/engine-sw-audio-rs) · [crates.io](https://crates.io/crates/engine-sw-audio) | **1,728 / 1,728 exact ARM golden bytes** | Engine Software — Stereo EIRE v1.x/v2.0 + Mono DirectSound A EIRE (`Mono16Ch`/`Mono8Ch`), 74 canonical ROMs |
| 13 | `cosmigo-sonix` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/sonix-rs) · [crates.io](https://crates.io/crates/cosmigo-sonix) | **2,688 / 2,688 exact ARM golden bytes** | Cosmigo Sonix — 3 ARM revisions + verbatim `MThd` MIDI export, 3 canonical ROMs |
| 14 | `natsume-audio` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/natsume-audio-rs) · [crates.io](https://crates.io/crates/natsume-audio) | **Verified ARM/PSG golden output** | Natsume Hybrid DMG PSG + DirectSound PCM dual-pipeline synth, 28 primary (30 total) canonical ROMs |
| 15 | `delaney-gba` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/delaney-gba-rs) · [crates.io](https://crates.io/crates/delaney-gba) | **Verified ARM/PSG golden output** | Michael Delaney / Allister Brimble Stereo DirectSound + PSG (`0xB6600004`), 17 primary (18 total) canonical ROMs |
| 16 | `fullfat-audio` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/fullfat-audio-rs) · [crates.io](https://crates.io/crates/fullfat-audio) | **Verified ARM golden output** | Full Fat Mono DirectSound (`RevA` / `RevB`) + sequence decoder, 16 canonical ROMs |
| 17 | `hudson-jp-audio` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/hudson-jp-audio-rs) · [crates.io](https://crates.io/crates/hudson-jp-audio) | **Verified ARM/PSG golden output** | Hudson / Red / Rocket Games JP 6-channel PSG + dual manual-FIFO DirectSound, 12 canonical ROMs |
| 18 | `skyworks-hybrid` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/skyworks-hybrid-rs) · [crates.io](https://crates.io/crates/skyworks-hybrid) | **Verified ARM/PSG golden output** | Skyworks 10.5 kHz Dual-FIFO Hybrid PSG+PCM (`Rev1` 6-ch / `Rev2` 8-ch), 9 primary (11 total) canonical ROMs |
| 19 | `webfoot-audio` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/webfoot-audio-rs) · [crates.io](https://crates.io/crates/webfoot-audio) | **Verified ARM stereo golden output** | Webfoot Technologies Stereo DirectSound (`15,978 Hz`, 15-ch IT tracker + 16 SFX, `RevA`/`RevB`), 9 canonical ROMs |
| 20 | `skyworks-pcm-stream` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/skyworks-pcm-stream-rs) · [crates.io](https://crates.io/crates/skyworks-pcm-stream) | **Verified ARM PCM golden output** | Skyworks 4-Channel DirectSound A Streaming PCM Mixer (`RevA` `8,001 Hz` / `RevB` `11,030 Hz`), 6 canonical ROMs |
| 21 | `torus-gba-audio` | `0.1.0` | [GitHub](https://github.com/JidouGhost-TL/torus-gba-audio-rs) · [crates.io](https://crates.io/crates/torus-gba-audio) | **Verified ARM DirectSound golden output** | Torus Games Stereo DirectSound Audio Engine (`Rev0`/`Rev1`/`Rev2`, `+21.05 MiB`), 20 retail ROMs |

---

## 3. CLI Usage (`gbakit audio`)

```sh
# 1. Auto-detect the GBA sound engine (or all engines on multi-cart ROMs) and inspect songs / soundpools:
gbakit audio scan path/to/game.gba [--all] [--json]

# 2. Export sequences (MIDI / MOD / S3M) and 16-bit WAV samples:
gbakit audio export path/to/game.gba -o out_audio/ [--song <id>]

# 3. Compile a ready-to-play SoundFont 2 (.sf2) bank from any supported engine:
gbakit audio soundfont path/to/game.gba -o game.sf2 [--json]

# 4. Low-level DirectSound WaveData PCM extraction or m4a song header dump:
gbakit sound wav path/to/game.gba --offset 0x45678 -o sample.wav
gbakit sound m4a path/to/game.gba --song-header 0x123400
```

*Updated 2026-12-05 06:00 UTC*
