# Hello Kitty Collection - Miracle Fashion Maker

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKTJ-r0-6f3d81ae707aa797.html)**

- **Full Release Title:** Hello Kitty Collection - Miracle Fashion Maker (Japan)
- **Game Code / Family:** `AKTJ` / `AKT`
- **Release Key:** `AKTJ-r0-6f3d81ae707aa797`
- **Engine / SDK Community:** `comm-027`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AKTJ-r0-6f3d81ae707aa797-boot.png) ![Live VRAM Tiles](screenshots/AKTJ-r0-6f3d81ae707aa797-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1209` · RLE (`0x30`): `0` · Compressed Pointer Tables: `8` · SDK Save Tags: `EEPROM_V121`
- **Live mGBA VRAM/PRAM Probe (600f):** `1077` non-zero tiles · `31` active palettes · VRAM ROM matches: `0/36` · PRAM ROM matches: `4/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,412,000 B (3.25 MiB) (40.67%) | 1,883 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 65,702 B (64.2 KiB) (0.78%) | 1 |
| **Unknown** | 4,910,906 B (4.68 MiB) (58.54%) | 1,512 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,396 |
| **Coverage %** | **41.46%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,915 / 3,396 (56.39%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,409 · 3,301,174 B (3.15 MiB)) · `gfx.gba-palette` (470 · 106,240 B (103.8 KiB)) · `compress.bios-huffman` (2 · 3,530 B (3.4 KiB)) · `audio.m4a-song-table` (1 · 864 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004873B0` | 475,824 B (464.7 KiB) | `7.009` bits/B | 0 |
| `0x00119C91` | 411,127 B (401.5 KiB) | `4.770` bits/B | 0 |
| `0x00720BCC` | 259,380 B (253.3 KiB) | `4.111` bits/B | 0 |
| `0x002BB2B7` | 235,937 B (230.4 KiB) | `5.113` bits/B | 0 |
| `0x00780730` | 164,752 B (160.9 KiB) | `2.694` bits/B | 0 |

- **Download Asset Map:** [`AKTJ-r0-6f3d81ae707aa797.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKTJ-r0-6f3d81ae707aa797.asset-map.json.gz) (160,938 B (157.2 KiB))

```sh
gzip -dk AKTJ-r0-6f3d81ae707aa797.asset-map.json.gz && gbakit map verify rom.gba AKTJ-r0-6f3d81ae707aa797.asset-map.json
gbakit assets export rom.gba --asset-map AKTJ-r0-6f3d81ae707aa797.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `2` `≥200`) · `8` relative `u32` TOCs · `292` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x67769c` · `0x6ee21c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4fe390`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4fe3d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c4924`, `0x119140`, `0x30b628`, `0x339b74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
