# F-Zero - Maximum Velocity

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFZE-r0-50c211f4299818f7.html)** · **[Save Format Map](F-Zero-Maximum-Velocity-Save-map)**

- **Full Release Title:** F-Zero - Maximum Velocity (USA, Europe)
- **Game Code / Family:** `AFZE` / `AFZ`
- **Release Key:** `AFZE-r0-50c211f4299818f7`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[F-Zero - Maximum Velocity Save Map](F-Zero-Maximum-Velocity-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/f-zero-maximum-velocity/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 231,231 B (225.8 KiB) (5.51%) | 668 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 60,336 B (58.9 KiB) (1.44%) | 1 |
| **Unknown** | 3,902,737 B (3.72 MiB) (93.05%) | 627 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,296 |
| **Coverage %** | **6.95%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 692 / 1,296 (53.40%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (17 · 157,527 B (153.8 KiB)) · `gfx.gba-palette` (646 · 60,992 B (59.6 KiB)) · `rom.multiboot` (1 · 8,236 B (8.0 KiB)) · `compress.bios-rle` (2 · 3,708 B (3.6 KiB)) · `audio.m4a-song-table` (1 · 576 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000B8ADC` | 388,900 B (379.8 KiB) | `6.894` bits/B | 0 |
| `0x002C4850` | 291,860 B (285.0 KiB) | `6.138` bits/B | 0 |
| `0x001B06A8` | 171,772 B (167.7 KiB) | `4.638` bits/B | 0 |
| `0x00366248` | 161,636 B (157.8 KiB) | `3.165` bits/B | 0 |
| `0x00099894` | 118,592 B (115.8 KiB) | `7.335` bits/B | 0 |

- **Download Asset Map:** [`AFZE-r0-50c211f4299818f7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFZE-r0-50c211f4299818f7.asset-map.json.gz) (82,719 B (80.8 KiB))

```sh
gzip -dk AFZE-r0-50c211f4299818f7.asset-map.json.gz && gbakit map verify rom.gba AFZE-r0-50c211f4299818f7.asset-map.json
gbakit assets export rom.gba --asset-map AFZE-r0-50c211f4299818f7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `11` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `263` OAM metasprite hits · FourCC archives: `GBFS`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03d95c`, `0x03da34`, `0x03da90` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03db50`, `0x03dbb4`, `0x03dc20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0497be`, `0x120db6`, `0x123c16`, `0x32a272`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
