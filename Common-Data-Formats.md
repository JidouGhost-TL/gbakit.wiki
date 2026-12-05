# Common GBA Data Formats (BIOS Codecs, VRAM/PRAM & DirectSound Audio)

Clean-room corpus scan across **1,393** header families (**91** Engine/SDK communities, **11.28 GiB** ROM bytes scanned).

## 1. BIOS Compression, Pointer-Table Scanning & Multi-Cart Dispatch

- **BIOS LZ77 (`0x10`) streams:** 611,240 across 858 families
- **Canonical RLE (`0x30`) streams:** 218,507 across 351 families
- **ROM pointer tables (`>=8` entries):** 103,802 (**11,564** pointing to BIOS-compressed assets)
- **Pointer-Table BIOS Compression Scanner (`gbakit map generate`):** Walks `0x08xxxxxx` pointer tables to recover BIOS `LZ77` / `Huffman` / `RLE` payloads that lack standalone magic headers (+13.6% to +15.8% mapped-ROM coverage lift on retail titles).
- **Multi-Cart Recursive Dispatch (`rom.multicart`):** Detects 64 KiB bank-aligned multi-cart compilation sub-ROMs and recursively dispatches asset-map scanners across each embedded cartridge image.
- **Third-Party Studio Codecs (`compress.studio-codecs`):** Symmetric encode/decode for `Hudson LZ`, `Konami` dictionary, `Shin'en Mode 7`, `RLE!` byte/halfword RLE, `SGGA` LZ+Huffman/Elias-gamma, Chunsoft `AT4P`/`AT3P`, Griptonite Mode-3 Elias-gamma LZ77+dictionary-RLE, and Sting 16-bit split-stream `LZ16`.
- **Non-Destructive Asset-Map Enrichment (`enrich_asset_map` & `asset-maps-v5`):** Automatically links `relations.palette` (**63.46%** of tile entries) and infers tile-grid `width` (**100%** of tile entries) across the corpus-wide **`asset-maps-v5`** refresh (**1,706 / 1,706** `gbakit map verify` PASS, **+155.57 MiB**) fused into honest **`rom-cartography-v6`** (**33.24%** accounted, `0` SVG firewall violations).
- **Level 1 & Level 2 Repack/Rebuild Suite (`replace_extent_in_rom`):** Verified across all 22 studio families (23/23 retail L1/L2 + 6/6 `libmgba` cold-boot proofs).

## 1.5. Symmetric Studio Container Formats (`FormatKit 0.1.19`)

`gbakit v0.2.3` ships **22 symmetric studio container modules** (Waves 1–4, **47 total registered formats** in `gbakit capabilities --json`) with byte-identical parse → pack round-trips and Level 1/2 whole-ROM repack/rebuild built on `FormatKit 0.1.19` layout primitives:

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
