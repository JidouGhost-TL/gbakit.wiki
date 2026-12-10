# Common GBA Data Formats (BIOS Codecs, VRAM/PRAM & DirectSound Audio)

Clean-room corpus scan across **1,393** header families (**91** Engine/SDK communities, **11.28 GiB** ROM bytes scanned).

## 1. BIOS Compression, Pointer-Table Scanning & Multi-Cart Dispatch

- **BIOS LZ77 (`0x10`) streams:** 611,240 across 858 families
- **Canonical RLE (`0x30`) streams:** 218,507 across 351 families
- **ROM pointer tables (`>=8` entries):** 103,802 (**11,564** pointing to BIOS-compressed assets)
- **Linear & Pointer-Table BIOS Compression Scanners (`gbakit map generate`):** Walks `0x08xxxxxx` pointer tables and performs verified linear ROM scans for BIOS `LZ77` (`0x10`), `Huffman` (`0x24`/`0x28`), and `RLE` (`0x30`) payloads.
- **Static Binary PPU-Transfer Scanner (`gfx.gba-vram-bg` / `gfx.gba-vram-obj`):** Pure-Rust ARM/Thumb backward simulator recovering headerless raw BG/OBJ VRAM graphics (`0x06000000..=0x06017FFF`) and Palette RAM (`0x05000000..=0x050003FF`) extents transferred via `SWI 0x0C` (`CpuFastSet`), `SWI 0x0B` (`CpuSet`), or inline `DMA3` (`0x040000D4..=0x040000DF`), including Stage-A constant calls and Stage-B pointer/descriptor tables.
- **Multi-Cart Recursive Dispatch (`rom.multicart`):** Detects 64 KiB bank-aligned multi-cart compilation sub-ROMs and recursively dispatches asset-map scanners across each embedded cartridge image.
- **Noisy Trailing-Padding Classifiers:** Deterministic LCG PRNG (`0x41C64E6D`/`0x6073`) and alternating 4 KiB noisy trailing-padding classifiers in `asset_map`.
- **Third-Party & Studio Codecs (`13` registered `compress.*` formats):** GBA BIOS (`LZ77`, `RLE`, `Huffman`, `Diff`), `compress.studio-codecs` (`Hudson LZ`, `Konami` dict, `Shin'en Mode 7`, `RLE!`, `SGGA`, `AT4P`/`AT3P`, Griptonite Mode-3, Sting `LZ16`), plus standalone symmetric codecs `compress.a2m-lzss`, `compress.natsume-le`, `compress.ez00`, `compress.nsp8`, `compress.webfoot-lz`, `compress.rnc2`, `compress.camelot-lz` (Format 0/1/2/DECOMP3 + Thumb BL BCJ), and `compress.yaz0-raw` (Classic NES / Famicom Mini Stage 2).
- **ROM Pointer-Table, Fixed-Stride Record-Table & First-Class `gba.data.schema` (`rom.pointer-table`, `rom.record-table`, `schema.formatkit-v1`, `gba.data.schema`):** `gbakit table scan <rom.gba> [--kind pointer|record|all]` discovers Wait State 0 (`0x08xxxxxx`) pointer tables and `RuntimeFixedRecords` fixed-stride record tables (with automatic `u8`/`u16`/`u32`/`rom_pointer` column inference), `gbakit table export-schema` exports ready-to-edit `formatkit.schema/1` JSON schemas for RFC-4180 CSV round-trip patching via `gbakit schema decode|verify|patch`, and **`gba.data.schema`** integrates declarative `formatkit.schema/1` ROM tables directly into `formatkit.asset-map.v1` with a 4-step verification gate in `gbakit map verify` (including bit-exact no-op patch checks), structured JSON/CSV extraction & byte-preserving replacement via `gbakit assets extract|replace`, and inline editing in the **[Offline Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)**.
- **Corpus-Wide `asset-maps-v10` & Honest `rom-cartography-v11` (`52.274%` Accounted):** Across all **1,706** canonical GBA ROMs (`13.389 GiB`, `14,376,720,096` bytes), `gbakit` achieves **`1,706 / 1,706`** `gbakit map verify` PASS (`5,721,441` entries), **`0 / 0 / 0`** `gametl.re map-sanity` (Quarantine / Auto-Fix / Warn), **`0 / 1,706`** SVG firewall violations, and **`52.274%` honest accounted** (`+19.03 pp` since `v6` `33.24%`):

| Honest Cartography Class (`rom-cartography-v11`) | Bytes | Corpus Share |
| --- | ---: | ---: |
| `asset_typed` (verified typed formats & codecs) | 5,305,864,626 | **36.906%** |
| `padding_free` (verified free / trailing padding) | 1,826,361,599 | **12.704%** |
| `code_static` (cleaned Ghidra `functions.tsv`) | 376,100,931 | **2.616%** |
| `code_cdl_only` (CDL-executed code outside static funcs) | 6,979,811 | **0.049%** |
| `asset_opaque` (untyped / opaque blobs) | 0 | **0.000%** |
| **`accounted` (Honest Total)** | **7,515,306,967** | **52.274%** |

- **Level 1 & Level 2 Repack/Rebuild Suite (`replace_extent_in_rom`):** Verified across Waves 1–7 symmetric studio families (23/23 retail L1/L2 + 6/6 `libmgba` cold-boot proofs).

## 1.5. Symmetric Studio Container & Media Formats (`gbakit v0.2.6` / `FormatKit =0.2.2` + `formatkit-schema =0.2.2`)

`gbakit v0.2.6` (`d57296d8`) registers **79 total formats** in `gbakit capabilities --json` — including **37 symmetric `studio.*` modules** (Waves 1–7), **13 `compress.*` codecs**, **5 `rom.*`** (incl. `rom.pointer-table` & `rom.record-table`), **3 `video.*`**, **3 `audio.*`**, **3 `archive.*`**, **3 `text.*`**, **2 `gfx.*`**, **2 `ereader.*`**, **2 `patch.*`**, **2 `schema`** (`schema.formatkit-v1` & first-class **`gba.data.schema`**), `code`, `link`, `save`, and `map` — with byte-identical parse → pack round-trips built on `FormatKit =0.2.2` and `formatkit-schema =0.2.2`:

| Module ID | Container Tags / Layout | Wave |
| --- | --- | --- |
| `studio.plt-engine` | `PLT0` / `IMG0` / `PAT0` (+`TIM0`) / `SCR0` / `TON0` multi-asset engine packs | Wave 1 |
| `studio.is-asc03` | `IS-ASC03` / `IS-ACG03` / `IS-MAP01` chunked map & graphics (`CLRF`, `CMNT`, `VER`, `PNL`, `MAP`, `LINK`, `MODE`, `END`) | Wave 1 |
| `studio.piff-rbhf` | `PIFF` / `RBHF` / `RBHH` relocatable modules (`BODY`, `PACK`, `PKDW`, `PKDL`, `RELC`, `GLOB`) & `GLOBAL_SET` | Wave 1 |
| `studio.riff-scr` | `RIFF` (standard & header-inclusive `SCR` framing), `SCR` `CODE` + `STR` tables & aligned name tables | Wave 1 |
| `studio.anim-fram` | `ANIM` / `FRAM` sprite animation packages (chunked `XY`/`FRAM`/`PAL`/`END CHAR`, tables, pools) | Wave 2 |
| `studio.mbm-mcm` | Paired `MBM0` / `MCM0` ROM asset packs (raw and `0x203` encoded payloads) | Wave 2 |
| `studio.map0` | `MAP0` 4bpp packed-pixel map containers | Wave 2 |
| `studio.mto0` | `MTO0` tagged key/value & compact record tables (multi-sentinel termination) | Wave 2 |
| `studio.brow` | `BROWN` named record directories (64B/30B fixed-stride) & aligned message banks | Wave 2 |
| `studio.pac3` | `PAC3` tagged control-word streams | Wave 2 |
| `studio.nitro-gba` | Nitro-GBA BOM-framed `RECN` / `RNAN` / `RGCN` / `KNBA` / `LBAL` cell, animation, tile & label containers | Wave 3 |
| `studio.jcg-engine` | `JSC0` tilemaps, `JCL0` BGR555 palette banks, `JCG0` 4bpp/8bpp tilesets & `AOB0` animated-object banks | Wave 3 |
| `studio.marker-bundles` | Marker-delimited multi-member studio bundles (`AGBJ`, `D233`, `CBA0`, `MLXP`, `CNML`) | Wave 3 |
| `studio.anp-engine` | `ANP` animation bundles, `HAP` (+`CG4`) sprite banks, `PLA` palette timelines & `PSI3` parameter scripts | Wave 3 |
| `studio.scrp` | `SCRP` bytecode & `NVAR` / `SVAR` / `FUNC` symbol-table script containers | Wave 3 |
| `studio.nsq0` | `NSQ0` 16-byte music event sequence tables with `0x2F` `END` terminator | Wave 3 |
| `studio.lv-dir` | `LV1`..`LV6` 4-byte-aligned level-name & GBA ROM-pointer directories | Wave 3 |
| `studio.webfoot` | Webfoot GBA `0x2C`-byte `AreaEntry` map tables & `ByteCodeInterpreter` script blobs | Wave 3 |
| `studio.chunsoft-siro-at4p` | Chunsoft `pksdir0` named ROM archives, `SIRO`/`SIR0` relocatable containers & `AT4P` (`AT4PX`/`AT4PN`) streams (`29.87 MiB`) | Wave 4 |
| `studio.griptonite-gfx` | Griptonite 4-mode graphics wrapper & Mode-3 Elias-gamma LZ77+dictionary-RLE banks (23 ROMs / `102.61 MiB`) | Wave 4 |
| `studio.sting-lz16` | Sting 16-bit split-stream `LZ16` compressed asset streams indexed by verified ROM pointer tables | Wave 4 |
| `studio.konami-kce-cardbank` | Konami KCE named virtual-filesystem (VFS) archives with fixed-stride ASCII directories | Wave 4 |
| `studio.a2m-archive` + `compress.a2m-lzss` | A2M master ROM archives (16-color palette tables, section dirs) & parameterized non-linear `A2M-LZSS` tilesets | Wave 5–6 |
| `studio.nfp` | `NFP1.1` / `NFP2.0` self-describing named virtual-filesystem (VFS) archives | Wave 5–6 |
| `studio.flightplan` | Flight-Plan shift-offset recursive sector archives with typed chunk/LZ77/ADPCM leaf validation | Wave 5–6 |
| `studio.konami-kce-cardart` | Code-anchored Konami KCE 6bpp/8bpp card-art mega-banks with symmetric 6bpp codec | Wave 5–6 |
| `studio.vicarious-visions-tiles` & `studio.vv-iso-level` | Vicarious Visions contiguous 4bpp/8bpp tileset packs & RLE isometric level banks (metatiles, row-indexed RLE tilemaps, palettes, hybrid tiles) | Wave 5–6 |
| `studio.climax-agb` | Climax Studios `AGB!`/`AGB*` 8bpp OAM meta-sprites (raw & BIOS RLE `0x30`) & column-span RLE billboards | Wave 5–6 |
| `studio.rocket-2n` | Rocket Company relative-`u32` bank archives (`ECD\x01` chunks, `end\x1a` sentinels) | Wave 5–6 |
| `studio.orbital-tiles` | Orbital Media pointer-table-anchored 8bpp isometric tile-cache banks | Wave 5–6 |
| `studio.sabarasa-vfs` | `SABAfs!!` named VFS archives with 12-byte directory & ASCII string tables | Wave 5–6 |
| `studio.bandai-mmm` | `MMM\0` multi-table media containers with embedded multi-block `MCM\0` payloads | Wave 5–6 |
| `video.fvgb`, `video.svq1-gba`, `gfx.gif`, `audio.stream53` | Embedded GBA video (`FVGB`, `SVQ1`), unaligned `GIF87a`/`GIF89a`, and chained `0x53`-tagged audio packet streams | Wave 5–6 |
| `compress.natsume-le`, `compress.ez00`, `compress.nsp8` | Natsume `Le` 2-bit-flag LZ77, `EZ00` LZ77 + 3-tree canonical Huffman, and `NSP8` reverse-order LZ+RLE (modes `0`/`1`/`4`) | Wave 5–6 |
| `studio.mistic-burp` | Mistic Software hierarchical Burp VFS archives (20-byte LE TOC, recursive sub-archives, Raw DEFLATE / RNC2 / BIOS Huff+LZ77; **+67.29 MiB** / 15 ROMs) | Wave 7 |
| `studio.griptonite-huff` | Griptonite Canonical Huffman (`0x20`, `max_bits` in `{18, 20}`) LSB-first graphics chunks (**+61.88 MiB** / 15 ROMs) | Wave 7 |
| `compress.webfoot-lz` | Webfoot Technologies 32-bit MSB-first bitstream LZ (`hdr8`/`hdr4`/raw) with ARM prologue-gated scanner (**+32.99 MiB** / 8 ROMs) | Wave 7 |
| `studio.griptonite-bg-m3` | Griptonite BG/Screen Mode-3 containers (flags, inline BGR555 palette, optional tilemap, Mode-3 payload; **+26.75 MiB** / 23 ROMs) | Wave 7 |
| `studio.camelot-archive` + `compress.camelot-lz` | Camelot GBA Master Asset Archives (self-pointer table + build timestamp, language-nibble masking, Format 0/1/2/DECOMP3 + Thumb BL BCJ; **+24.94 MiB** / 4 ROMs) | Wave 7 |
| `compress.rnc2` | Rob Northen Compression Method 2 (`RNC\x02`, 18-byte BE header, dual CRC-16 `0xA001`; **+7.22 MiB** / 5 ROMs) | Wave 7 |
| `compress.yaz0-raw` | Headerless Yaz0-style LZSS codec (Classic NES / Famicom Mini Stage 2 emulator payloads) | Wave 7 |

## 2. SDK Save-Media Tag Cross-Check

Cross-checked **1,064** embedded SDK ASCII tags against observed mGBA battery-save media: **559 exact matches**, **0 mismatches**, **505 tag-only**, 4 media-only.

| SDK Save Tag Prefix | Families |
| --- | ---: |
| `EEPROM_V` | 716 |
| `SRAM_V` | 200 |
| `SRAM_F_V` | 77 |
| `FLASH_V` | 45 |
| `FLASH512_V` | 44 |
| `FLASH1M_V` | 8 |

## 3. Live mGBA VRAM & PRAM Ground-Truth Probes (91 / 91 Communities)

- Communities with exact 256B ROM-to-VRAM block matches: **40** (666,880 bytes)
- Communities with exact 256B ROM-to-PRAM palette block matches: **55** (25,344 bytes)

## 4. Multi-Engine Audio & DirectSound WaveData PCM (21 Engines · 93.54% Synth Coverage)

Across the canonical GBA corpus, `gbakit` supports **21 distinct GBA sound engines** (**1,535 / 1,641 = 93.54%** of GBA-audio-capable ROMs, **0.00% FP**, including **20** Torus Games ROMs via `torus-gba-audio v0.1.0`), backed by **21 / 21** published standalone `#![no_std]` Rust synth crates (**23** standalone GBA crates on `crates.io`). See **[Audio Engines](Audio-Engines)** for the complete 21-engine specification table, crate links, ARM7TDMI golden byte counts, and CLI usage.

### DirectSound WaveData PCM Samples by Community

| Community | Maker | ROMs Matched | PCM Samples | Looped | Total PCM | Top Titles |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `comm-047` | Nintendo | 11 / 11 | 915 | 426 | 4,769.0 KB | Metroid Fusion (Europe) (En, (111), Metroid Fusion (Europe) (En, (111), Miteluode - Lingdian Renwu ( (77) |
| `comm-008` | — | 21 / 31 | 92 | 4 | 3,364.7 KB | Fantastic 4 (USA) (9), Fantastici 4, I (Italy) (9), Fantastic 4 (Europe) (9) |
| `unclustered` | — | 5 / 9 | 47 | 0 | 1,876.1 KB | I Spy Challenger! (USA) (31), Spider-Man - Battle for New  (6), Pferd & Pony - Mein Pferdeho (4) |
| `comm-004` | — | 6 / 6 | 40 | 0 | 2,210.2 KB | Spider-Man 2 (USA, Europe) (12), Spider-Man 2 (Italy) (12), Let's Ride! - Sunshine Stabl (4) |
| `comm-015` | Disney Interactive | 2 / 2 | 10 | 0 | 130.7 KB | Kim Possible 2 - Drakken's D (5), Kim Possible 2 - Drakken's D (5) |
| `comm-087` | Zoo Digital | 4 / 4 | 8 | 0 | 243.1 KB | Chicken Shoot (USA) (2), Chicken Shoot (Europe) (En,F (2), Chicken Shoot 2 (USA) (2) |
| `comm-003` | — | 1 / 2 | 6 | 0 | 164.2 KB | Bookworm (USA) (6), GT Racers (Europe) (En,Fr,De (0) |
| `comm-006` | — | 2 / 2 | 2 | 0 | 308.0 KB | Babar to the Rescue (USA) (E (1), Land Before Time, The - Into (1) |
| `comm-071` | BAM! Entertainment | 1 / 1 | 2 | 0 | 310.8 KB | Adventures of Mr. Bean (Euro (2) |
| `comm-020` | — | 0 / 2 | 0 | 0 | 0.0 KB | Bratz (USA) (En,Fr,Es) (0), Bratz (Europe) (En,Fr,De,Es, (0) |
