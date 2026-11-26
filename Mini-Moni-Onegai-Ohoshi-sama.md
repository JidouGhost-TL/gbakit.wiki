# Mini Moni. - Onegai Ohoshi-sama!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOHJ-r0-c075e7b12184a5ce.html)**

- **Full Release Title:** Mini Moni. - Onegai Ohoshi-sama! (Japan)
- **Game Code / Family:** `AOHJ` / `AOH`
- **Release Key:** `AOHJ-r0-c075e7b12184a5ce`
- **Engine / SDK Community:** `comm-080`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AOHJ-r0-c075e7b12184a5ce-boot.png) ![Live VRAM Tiles](screenshots/AOHJ-r0-c075e7b12184a5ce-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `822` non-zero tiles · `25` active palettes · VRAM ROM matches: `103/103` · PRAM ROM matches: `3/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 292,660 B (285.8 KiB) (3.49%) | 1,312 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 416,820 B (407.1 KiB) (4.97%) | 1 |
| **Unknown** | 7,679,128 B (7.32 MiB) (91.54%) | 1,257 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,570 |
| **Coverage %** | **8.46%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,385 / 2,570 (53.89%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,309 · 288,608 B (281.8 KiB)) · `audio.m4a-song-table` (1 · 2,032 B (2.0 KiB)) · `compress.bios-huffman` (1 · 1,828 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00386D78` | 721,824 B (704.9 KiB) | `1.415` bits/B | 1 |
| `0x007484D4` | 180,820 B (176.6 KiB) | `0.180` bits/B | 0 |
| `0x000B6EFC` | 171,788 B (167.8 KiB) | `6.652` bits/B | 0 |
| `0x000ED70C` | 139,780 B (136.5 KiB) | `6.797` bits/B | 0 |
| `0x0077F0B8` | 111,380 B (108.8 KiB) | `0.187` bits/B | 0 |

- **Download Asset Map:** [`AOHJ-r0-c075e7b12184a5ce.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AOHJ-r0-c075e7b12184a5ce.asset-map.json.gz) (150,399 B (146.9 KiB))

```sh
gzip -dk AOHJ-r0-c075e7b12184a5ce.asset-map.json.gz && gbakit map verify rom.gba AOHJ-r0-c075e7b12184a5ce.asset-map.json
gbakit assets export rom.gba --asset-map AOHJ-r0-c075e7b12184a5ce.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`26` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `7` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `1` `≥200`) · `12` relative `u32` TOCs · `318` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000344`, `0x000948`, `0x0009e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001850`, `0x0019f4`, `0x001b6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e45da`, `0x0e9d12`, `0x10e0fa`, `0x10ece6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
