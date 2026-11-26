# Hamster Club 4 - Shigetchi Daidassou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4KJ-r0-e32b4af1802c89d7.html)**

- **Full Release Title:** Hamster Club 4 - Shigetchi Daidassou (Japan)
- **Game Code / Family:** `A4KJ` / `A4K`
- **Release Key:** `A4KJ-r0-e32b4af1802c89d7`
- **Engine / SDK Community:** `comm-043`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A4KJ-r0-e32b4af1802c89d7-boot.png) ![Live VRAM Tiles](screenshots/A4KJ-r0-e32b4af1802c89d7-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `454` · RLE (`0x30`): `0` · Compressed Pointer Tables: `12` · SDK Save Tags: `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `914` non-zero tiles · `24` active palettes · VRAM ROM matches: `0/115` · PRAM ROM matches: `1/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,066,475 B (1.97 MiB) (24.63%) | 1,245 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 90,928 B (88.8 KiB) (1.08%) | 1 |
| **Unknown** | 6,231,205 B (5.94 MiB) (74.28%) | 1,102 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,348 |
| **Coverage %** | **25.72%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,339 / 2,348 (57.03%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (465 · 1,960,379 B (1.87 MiB)) · `gfx.gba-palette` (778 · 105,536 B (103.1 KiB)) · `audio.m4a-song-table` (1 · 368 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00336654` | 440,500 B (430.2 KiB) | `7.263` bits/B | 0 |
| `0x005A28F4` | 412,748 B (403.1 KiB) | `3.106` bits/B | 0 |
| `0x003A1F28` | 322,524 B (315.0 KiB) | `7.131` bits/B | 0 |
| `0x00718434` | 294,620 B (287.7 KiB) | `6.564` bits/B | 0 |
| `0x00624D24` | 292,076 B (285.2 KiB) | `5.988` bits/B | 0 |

- **Download Asset Map:** [`A4KJ-r0-e32b4af1802c89d7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4KJ-r0-e32b4af1802c89d7.asset-map.json.gz) (136,400 B (133.2 KiB))

```sh
gzip -dk A4KJ-r0-e32b4af1802c89d7.asset-map.json.gz && gbakit map verify rom.gba A4KJ-r0-e32b4af1802c89d7.asset-map.json
gbakit assets export rom.gba --asset-map A4KJ-r0-e32b4af1802c89d7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `31` · LZ77 `0x11/12`: `42` · Huffman `0x13`: `19` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `323` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000888`, `0x01711c`, `0x0171b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017588`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05adae`, `0x0a635e`, `0x0e138a`, `0x19b5ba`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
