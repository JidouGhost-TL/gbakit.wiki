# EZ-Talk - Shokyuu Hen 1

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A22J-r0-4b00b0e92b6fab65.html)** · **[Save Format Map](EZ-Talk-Shokyuu-Hen-1-Save-map)**

- **Full Release Title:** EZ-Talk - Shokyuu Hen 1 (Japan)
- **Game Code / Family:** `A22J` / `A22`
- **Release Key:** `A22J-r0-4b00b0e92b6fab65`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A22J-r0-4b00b0e92b6fab65-boot.png) ![Loaded](screenshots/A22J-r0-4b00b0e92b6fab65-loaded.png) ![Live VRAM Tiles](screenshots/A22J-r0-4b00b0e92b6fab65-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[EZ-Talk - Shokyuu Hen 1 Save Map](EZ-Talk-Shokyuu-Hen-1-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/ez-talk-shokyuu-hen-1/ez-talk-shokyuu-hen-1.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ez-talk-shokyuu-hen-1/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`
- **Live mGBA VRAM/PRAM Probe (600f):** `1395` non-zero tiles · `18` active palettes · VRAM ROM matches: `168/178` · PRAM ROM matches: `2/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 81,216 B (79.3 KiB) (0.97%) | 278 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,539,355 B (2.42 MiB) (30.27%) | 1 |
| **Unknown** | 5,768,037 B (5.50 MiB) (68.76%) | 255 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 534 |
| **Coverage %** | **31.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 280 / 534 (52.43%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (276 · 74,592 B (72.8 KiB)) · `audio.m4a-song-table` (1 · 6,432 B (6.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004F19F8` | 419,304 B (409.5 KiB) | `3.455` bits/B | 0 |
| `0x00111E34` | 391,364 B (382.2 KiB) | `6.345` bits/B | 0 |
| `0x001A7FEC` | 319,068 B (311.6 KiB) | `6.422` bits/B | 0 |
| `0x00558000` | 245,925 B (240.2 KiB) | `3.942` bits/B | 0 |
| `0x00171718` | 223,412 B (218.2 KiB) | `6.297` bits/B | 0 |

- **Download Asset Map:** [`A22J-r0-4b00b0e92b6fab65.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A22J-r0-4b00b0e92b6fab65.asset-map.json.gz) (35,360 B (34.5 KiB))

```sh
gzip -dk A22J-r0-4b00b0e92b6fab65.asset-map.json.gz && gbakit map verify rom.gba A22J-r0-4b00b0e92b6fab65.asset-map.json
gbakit assets export rom.gba --asset-map A22J-r0-4b00b0e92b6fab65.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`11` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `7` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `3` relative `u32` TOCs · `135` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0783e4`, `0x099a18`, `0x20871c`, `0x3033de`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
