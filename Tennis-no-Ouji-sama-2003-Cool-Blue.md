# Tennis no Ouji-sama 2003 - Cool Blue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9LJ-r0-c23eaba28241fc2d.html)** · **[Save Format Map](Tennis-no-Ouji-sama-2003-Cool-Blue-Save-map)**

- **Full Release Title:** Tennis no Ouji-sama 2003 - Cool Blue (Japan)
- **Game Code / Family:** `A9LJ` / `A9L`
- **Release Key:** `A9LJ-r0-c23eaba28241fc2d`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A9LJ-r0-c23eaba28241fc2d-boot.png) ![Loaded](screenshots/A9LJ-r0-c23eaba28241fc2d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis no Ouji-sama 2003 - Cool Blue Save Map](Tennis-no-Ouji-sama-2003-Cool-Blue-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-no-ouji-sama-2003-cool-blue/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `161` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,293,446 B (6.96 MiB) (43.47%) | 2,055 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 764,077 B (746.2 KiB) (4.55%) | 1 |
| **Unknown** | 8,719,693 B (8.32 MiB) (51.97%) | 1,970 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,026 |
| **Coverage %** | **48.03%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,872 / 4,026 (46.50%) | — |

- **Top Identified Formats:** `audio.konami-sample` (489 · 5,740,798 B (5.47 MiB)) · `compress.bios-lz77` (161 · 1,128,956 B (1.08 MiB)) · `gfx.gba-palette` (1,403 · 423,136 B (413.2 KiB)) · `compress.bios-rle` (1 · 364 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0097BEC0` | 162,240 B (158.4 KiB) | `5.213` bits/B | 3 |
| `0x009ABF48` | 91,228 B (89.1 KiB) | `5.689` bits/B | 0 |
| `0x00030728` | 66,004 B (64.5 KiB) | `6.107` bits/B | 0 |
| `0x00081628` | 64,376 B (62.9 KiB) | `6.552` bits/B | 0 |
| `0x0004091C` | 61,908 B (60.5 KiB) | `6.047` bits/B | 0 |

- **Download Asset Map:** [`A9LJ-r0-c23eaba28241fc2d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9LJ-r0-c23eaba28241fc2d.asset-map.json.gz) (251,257 B (245.4 KiB))

```sh
gzip -dk A9LJ-r0-c23eaba28241fc2d.asset-map.json.gz && gbakit map verify rom.gba A9LJ-r0-c23eaba28241fc2d.asset-map.json
gbakit assets export rom.gba --asset-map A9LJ-r0-c23eaba28241fc2d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `2` `≥200`) · `5` relative `u32` TOCs · `252` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x516cc0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000670`, `0x0006f0`, `0x00071c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bc4`, `0x022924`, `0x029e70`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0313c8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x032848`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0dcc1e`, `0x2a5d1e`, `0x2aa708`, `0x917cd6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
