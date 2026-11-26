# Serious Sam Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AENE-r0-e35b4ec9b8df2631.html)**

- **Full Release Title:** Serious Sam Advance (USA) (En,Fr,De)
- **Game Code / Family:** `AENE` / `AEN`
- **Release Key:** `AENE-r0-e35b4ec9b8df2631`
- **Engine / SDK Community:** `comm-044`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AENE-r0-e35b4ec9b8df2631-boot.png) ![Live VRAM Tiles](screenshots/AENE-r0-e35b4ec9b8df2631-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `53` · RLE (`0x30`): `4` · Compressed Pointer Tables: `2` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/7` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,032,405 B (1008.2 KiB) (12.31%) | 717 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 395,032 B (385.8 KiB) (4.71%) | 1 |
| **Unknown** | 6,961,171 B (6.64 MiB) (82.98%) | 584 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,302 |
| **Coverage %** | **17.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 734 / 1,302 (56.37%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (55 · 855,051 B (835.0 KiB)) · `gfx.gba-palette` (654 · 113,568 B (110.9 KiB)) · `compress.bios-rle` (6 · 62,506 B (61.0 KiB)) · `audio.m4a-song-table` (1 · 1,088 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00526EEB` | 2,579,037 B (2.46 MiB) | `7.305` bits/B | 0 |
| `0x0037AB94` | 374,528 B (365.8 KiB) | `4.755` bits/B | 0 |
| `0x00330814` | 195,484 B (190.9 KiB) | `6.021` bits/B | 0 |
| `0x00201180` | 194,160 B (189.6 KiB) | `6.055` bits/B | 0 |
| `0x0012243C` | 164,000 B (160.2 KiB) | `6.201` bits/B | 0 |

- **Download Asset Map:** [`AENE-r0-e35b4ec9b8df2631.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AENE-r0-e35b4ec9b8df2631.asset-map.json.gz) (71,726 B (70.0 KiB))

```sh
gzip -dk AENE-r0-e35b4ec9b8df2631.asset-map.json.gz && gbakit map verify rom.gba AENE-r0-e35b4ec9b8df2631.asset-map.json
gbakit assets export rom.gba --asset-map AENE-r0-e35b4ec9b8df2631.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,019` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `3` `≥200`) · `176` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x014d8c`, `0x014da8`, `0x014e14` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0151c0`, `0x015218`, `0x015340`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ad782`, `0x0b1382`, `0x3fa0dc`, `0x483906`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
