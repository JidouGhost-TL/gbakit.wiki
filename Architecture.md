# `gbakit` & `formatkit` Architecture for GBA Asset & Data Formats

This document defines how GBA asset, compression, graphics, audio, archive, and save formats map between **`formatkit`** (platform-neutral Rust foundations) and **`gbakit`** (the GBA-specific toolkit mirroring `swankit`).

## 1. Boundary: `formatkit` vs. `gbakit`

| Layer | Reused from `formatkit` | Unique to GBA (`gbakit` crates) | Graduation Candidates to `formatkit` |
|---|---|---|---|
| **Cartridge & ROM** | `formatkit-core` (`Reader`, `Source`, budgets, errors, `padding::detect_rom_padding`, `fixed_field`) | `gba-rom`: 192-byte AGB header, complement checksum, `0x08000000` bus addressing, SDK save-type tags (`EEPROM_V`, `SRAM_V`, `FLASH*_V`), true payload size vs hardware padding | — |
| **Compression** | `formatkit-codec` (bounded streams, consumed-stream extents, `inflate`/`deflate`/`okumura`/`rnc`) | `gba-compress`: GBA BIOS SWI framing — **LZ77 (`0x10`, SWI `0x11`/`0x12`)**, **Huffman 4/8-bit (`0x24`/`0x28`, SWI `0x13`)**, **RLE (`0x30`, SWI `0x14`)**, **Diff-Filter (`0x81`/`0x82`)** | Nintendo BIOS LZ77/Huffman/RLE are shared with NDS/3DS; can graduate to `formatkit-codec` once battle-tested |
| **Graphics & Palettes** | `formatkit-pixel` (packed pixels, palettes, channel masks), `formatkit-core` (`Image`) | `gba-gfx`: `BGR555` (`0x05000000`) palettes, `8×8` 4bpp/8bpp GBA linear tiles, `SCR` tilemaps (H/V flip + palette bank), Mode 3/4 framebuffers (`decode_mode3_image`, `decode_mode4_image`), **OAM** (`0x07000000`) sprite decoding, live VRAM (`0x06000000`) ground-truth matching | `BGR555` channel layout & generic 4bpp/8bpp tiled planar/linear helpers fit `formatkit-pixel` |
| **Archives & Containers** | `formatkit-archive` (mounted browsing, extraction sinks), `formatkit-layout` (`FixedStrideOffsetTable`, `TableSizeMode`, tables, records, resident edits) | `gba-assets` + `gba-discover`: `0x08xxxxxx` pointer-table detection, fixed-stride offset table parser, magic-headered engine containers (scoped to our **91 Engine/SDK communities**), `swankit`-style asset-map verify/extract/replace with reserved-capacity tracking | Generic pointer-table / offset-table container primitives fit `formatkit-layout` / `formatkit-archive` |
| **Text & Fonts** | `formatkit-layout`, `formatkit-core` (`fixed_field`) | `gba-text`: Shift-JIS / ASCII / custom tile-font table decoders & encoders | — |
| **Audio & Music** | `formatkit-core` (`Pcm` 16-bit mono) | `gba-sound`: DirectSound 8-bit signed PCM sample headers (`extract_pcm`), DMA1/2 FIFO (`0x040000A0`/`0xA4`) + Timer0/1 frequency tables, engine-grouped music-driver tables | — |
| **Saves** | `formatkit-core` (`padding::is_blank_save`, `classify_save_padding`), `formatkit-layout` (`patch_bytes`, `patched_bytes`, field definitions, resident edits, transactional repair) | `gba-save`: EEPROM 4K/64K, SRAM 256K, Flash 512K/1M definitions, zero-allocation uniform padding classifier, 25 checksum algorithms, EEPROM `rev8` block reversal, verification, repair, and field decode/edit | — |
| **CLI / Python / Corpus** | `formatkit-catalog`, `formatkit-runtime`, `formatkit-corpus-test` | `gbakit` umbrella, `gbakit-cli`, `gbakit-py` (PyO3 abi3 wheel mirroring `swankit-py`) | — |

## 2. Clean-Room & Extent Rules (Inherited from `swankit` & `formatkit`)

1. **Zero embedded ROMs or game-specific symbols:** All format definitions and asset maps are external JSON specs; corpus tests use `FORMATKIT_CORPUS_DIR` and `tools/run-corpus-safe.sh`.
2. **Consumed-stream extent tracking:** Every BIOS LZ77/Huffman/RLE decoder returns both the decoded bytes and exact `consumed_bytes` so in-place asset replacement preserves allocation capacity and never overwrites adjacent ROM data.
3. **Engine-first discovery:** Format reverse engineering is organized by our **91 clean-room Engine/SDK communities** (`data/engine-graph.json`) so cracking one archive/audio/text format unlocks every game in that community.
4. **Hardware ground-truth validation:** Graphics and palette leads are validated against live mGBA `VRAM` (`0x06000000`), `PRAM` (`0x05000000`), and `OAM` (`0x07000000`) snapshots—never guessed from raw byte heuristics alone.

---

## Current `gbakit` Workspace Layout (on `formatkit 0.1.9`)

| Crate | Responsibility | `formatkit` / Synth Primitives Used |
| --- | --- | --- |
| `gba-rom` | 192-byte AGB header parser, complement check, ROM bus mapping (`0x08000000`), SDK save-tag scanner, ROM pointer-table scanner, Multiboot (`0x02000000`) header helpers | `formatkit_core::{Reader, PointerTable, scan_u32_pointer_tables, Endian, Error, Result}` |
| `gba-compress` | Complete GBA BIOS codecs: LZ77 (`0x10` WRAM/VRAM), LZ11, RLE (`0x30`), Huffman 4/8-bit decode & encode (`0x24`/`0x28`), `BitUnPack` (`SWI 0x10`), `Diff8`/`Diff16` delta filters (`0x81`/`0x82`), plus studio codecs (Hudson LZ, Konami Dict, Shin'en Mode 7) | `formatkit_core::MsbInterleavedBitReader`, `formatkit_codec::{DecodeOutcome, sliding_window::append_match, delta::*}` |
| `gba-gfx` | BGR555 palettes, allocation-free 4bpp/8bpp tiles, **4bpp/8bpp graphics ripper** (palettes, tilesets, tilemaps, sprites), OAM sprites & affine matrices (`ObjAttr`/`ObjAffine`), text BG compositor, Mode 3/4 framebuffers, 1bpp/2bpp font glyphs | `formatkit_pixel::{rgba5551_to_rgba, unpack_4bpp_into, pack_4bpp_into, unpack_1bpp_into, unpack_2bpp_into, apply_palette, NibbleOrder, BitOrder, IndexPolicy}` |
| `gba-sound` | Multi-engine GBA audio toolkit covering all **[10 GBA sound engines](Audio-Engines)**: Nintendo M4A/Sappy (6 ARM variants), Shin'en GAX (3 versions), Factor 5 MusyX, Krawall (3 revisions + MOD/S3M), Konami KCE / RelocBank32 (6 revisions across 216 ROMs), Rareware GBA (4 ARM revisions), Logik State GBAModPlay (6 ARM revisions + 4-bit IMA ADPCM), Southpaw GBA (5 ARM/Thumb revisions + 5-frame echo), Nintendo R&D1 "Kaede" (2 ARM revisions + verbatim `.mid`), and Paragon 5 GBASS (2 ARM revisions) — delegating byte-exact DSP/mixing to all **10 / 10** published standalone crates (`m4a`, `gax`, `musyx`, `krawall`, `konami-kce`, `rare-audio`, `logik-state`, `southpaw-audio`, `rd1-kaede`, `paragon5`) | `formatkit_core::{Reader, Error, Result}`, `m4a`, `gax`, `musyx`, `krawall`, `konami-kce`, `rare-audio`, `logik-state`, `southpaw-audio`, `rd1-kaede`, `paragon5` |
| `gba-save` | Declarative GBA battery-save schema engine, 25+ checksum algorithms (`sum8`/`16`/`32`, word-sums, `xor`, `SumXor16Le`, `Rol32AddLe`, `Crc16`/`Crc16Xmodem`), transparent EEPROM `rev8` block reversal, `SaveGeometry` padding detection/trimming, verification, repair, and field decode/edit | `formatkit_core::checksum::*` |
| `gba-saves` | Embedded registry of **549 clean-room verified GBA save definitions (531 mapped titles)** verified against real `.sav` binaries | `gba-save` |
| `gba-patches` | Embedded registry of **[82 verified clean-room `.ips` debug-menu micro-patches](Debug-Menus)** (Waves 1–12), **[193 verified button-combo cheats](Button-Combo-Cheats)** (Waves 1–3), and unified IPS / UPS / BPS patcher | `formatkit_patch::{ips, ups, bps, vli}` |
| `gbakit` / `gbakit-cli` | Facade crate and CLI (`info`/`inspect`, `analyze`, `rom`, `multiboot`, `compress`, `patch`, `cheat`, `save`, `sound`, `audio scan/export/soundfont`, `link`, `sensor`, `gfx rip/tile4`) | `formatkit-patch` |
