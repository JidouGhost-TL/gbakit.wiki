# GBAKit & Clean-Room GBA Format Research Wiki

Clean-room documentation of Game Boy Advance (AGB) binary formats, BIOS compression codecs, PPU graphics, DirectSound audio, Engine/SDK communities, and battery save (`.sav`) schemas backing **[`gbakit`](https://github.com/JidouGhost-TL/gbakit)** and **[`formatkit`](https://github.com/JidouGhost-TL/formatkit)**.

> **Clean-Room Policy:** All findings in this wiki are derived strictly from original cartridge bytes, trace-guided headless Ghidra decompilation, headless mGBA execution/memory probes, and controlled save-file experiments. Zero third-party game-specific decompilations, symbol maps, or cheat tables are used.

## Corpus Research Snapshot (2026-11-22 00:41 UTC)

| Research Area | Measured Coverage |
| --- | --- |
| **Cataloged Corpus** | **3,377** unique ROMs across **1,708** header families (`3,092` captured) |
| **Trace-Guided Ghidra Decompilation** | **3,036** ROMs watchdog-`PASS` (**535,715** decompiled ARM/Thumb functions) |
| **Engine / SDK Graph** | **91** Louvain communities (`Q = 0.8216`) across **1,393** header families |
| **BIOS Compression & SDK Save Tags** | **1,393** families scanned: **611,240** LZ77 (`0x10`), **218,507** RLE (`0x30`), **11,564** compressed pointer tables, **1,064** SDK save tags (`0` mismatches) |
| **Live VRAM/PRAM & DirectSound PCM** | **91/91** VRAM/PRAM ground-truth probes; **1,122** DirectSound PCM samples (`13.06 MB`) across **53/70** audio ROMs |
| **Battery Save Profiling & Verification** | **884** non-blank `.sav` profiled; **510** cold-reload verified (**52** 1-byte checksums confirmed); **14** Play-to-Save titles with paired pre/post `.ss` states |
| **Reverse-Engineered Save Formats** | **[62 titles mapped](Save-Formats-Index)** (`1,112` fields, `279` caller chains, `103` Python-verified checksums) |

## Wiki Sections

- **[Architecture](Architecture)** — How `gbakit` layers on `formatkit 0.1.1` (`formatkit-core`, `formatkit-pixel`, `formatkit-codec`).
- **[Save Formats Index](Save-Formats-Index)** — Full per-game save format specifications, writer/reader caller chains, verified checksum algorithms, field maps, and fuzzing plans.
- **[Assets, Codecs, VRAM & Audio](Assets-Codecs-Audio)** — Corpus-wide BIOS LZ77/RLE/pointer-table counts, SDK save-tag cross-checks, live VRAM/PRAM matches, and DirectSound PCM distributions.
- **[Engine & SDK Communities](Engine-SDK-Communities)** — All 91 clean-room Louvain Engine/SDK clusters.
- **[Trace-Guided Ghidra & Hardware MMIO](Ghidra-Hardware-MMIO)** — Hardware register footprints (`PPU`, `SRAM/Flash`, `DMA`, `Audio`, `Timers`, `KeyInput`, `IRQ`, `Link`).
