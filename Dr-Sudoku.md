# Dr. Sudoku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUOE-r0-e8bc4bb89e290c41.html)** · **[Save Format Map](Dr-Sudoku-Save-map)**

- **Full Release Title:** Dr. Sudoku (USA)
- **Game Code / Family:** `BUOE` / `BUO`
- **Release Key:** `BUOE-r0-e8bc4bb89e290c41`
- **Engine / SDK Community:** `comm-057`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dr. Sudoku Save Map](Dr-Sudoku-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dr-sudoku/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 74,228 B (72.5 KiB) (1.77%) | 302 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,431,248 B (2.32 MiB) (57.97%) | 1 |
| **Unknown** | 1,688,828 B (1.61 MiB) (40.26%) | 226 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 529 |
| **Coverage %** | **59.74%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 314 / 529 (59.36%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (299 · 68,128 B (66.5 KiB)) · `compress.bios-lz77` (1 · 5,684 B (5.6 KiB)) · `audio.m4a-song-table` (1 · 224 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00090E28` | 448,140 B (437.6 KiB) | `7.046` bits/B | 0 |
| `0x00048318` | 274,688 B (268.2 KiB) | `6.844` bits/B | 0 |
| `0x000350FC` | 78,332 B (76.5 KiB) | `7.210` bits/B | 5 |
| `0x0012F1B4` | 52,000 B (50.8 KiB) | `5.443` bits/B | 0 |
| `0x00022E04` | 47,536 B (46.4 KiB) | `2.060` bits/B | 0 |

- **Download Asset Map:** [`BUOE-r0-e8bc4bb89e290c41.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUOE-r0-e8bc4bb89e290c41.asset-map.json.gz) (27,434 B (26.8 KiB))

```sh
gzip -dk BUOE-r0-e8bc4bb89e290c41.asset-map.json.gz && gbakit map verify rom.gba BUOE-r0-e8bc4bb89e290c41.asset-map.json
gbakit assets export rom.gba --asset-map BUOE-r0-e8bc4bb89e290c41.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`20` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `9` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `59` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0051d4`, `0x0052c4`, `0x00532c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0056e0`, `0x0059b8`, `0x005a1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0195d2`, `0x0923f2`, `0x0e74d4`, `0x0e9d5a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
