# Shin Megami Tensei II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5TJ-r0-819a6a19a40bfbe7.html)** · **[Save Format Map](Shin-Megami-Tensei-II-Save-map)**

- **Full Release Title:** Shin Megami Tensei II (Japan)
- **Game Code / Family:** `A5TJ` / `A5T`
- **Release Key:** `A5TJ-r0-819a6a19a40bfbe7`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A5TJ-r0-819a6a19a40bfbe7-boot.png) ![Loaded](screenshots/A5TJ-r0-819a6a19a40bfbe7-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shin Megami Tensei II Save Map](Shin-Megami-Tensei-II-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shin-megami-tensei-ii/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `989` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 290,834 B (284.0 KiB) (3.47%) | 1,223 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 53,440 B (52.2 KiB) (0.64%) | 1 |
| **Unknown** | 8,044,334 B (7.67 MiB) (95.90%) | 1,123 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,347 |
| **Coverage %** | **4.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,275 / 2,347 (54.32%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,220 · 286,720 B (280.0 KiB)) · `audio.m4a-song-table` (1 · 3,192 B (3.1 KiB)) · `compress.bios-huffman` (1 · 730 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00110148` | 4,706,876 B (4.49 MiB) | `6.928` bits/B | 0 |
| `0x0058DFFC` | 2,510,660 B (2.39 MiB) | `7.270` bits/B | 8 |
| `0x000C581C` | 62,348 B (60.9 KiB) | `6.570` bits/B | 0 |
| `0x000D6624` | 56,288 B (55.0 KiB) | `6.608` bits/B | 0 |
| `0x000B5B00` | 42,500 B (41.5 KiB) | `6.422` bits/B | 0 |

- **Download Asset Map:** [`A5TJ-r0-819a6a19a40bfbe7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5TJ-r0-819a6a19a40bfbe7.asset-map.json.gz) (137,680 B (134.5 KiB))

```sh
gzip -dk A5TJ-r0-819a6a19a40bfbe7.asset-map.json.gz && gbakit map verify rom.gba A5TJ-r0-819a6a19a40bfbe7.asset-map.json
gbakit assets export rom.gba --asset-map A5TJ-r0-819a6a19a40bfbe7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `5` `≥200`) · `9` relative `u32` TOCs · `334` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0deec0`, `0x0def40`, `0x0def6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0df2cc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0ae360`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17535a`, `0x211298`, `0x24fcde`, `0x2610c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
