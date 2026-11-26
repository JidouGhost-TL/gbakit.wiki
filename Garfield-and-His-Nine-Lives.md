# Garfield and His Nine Lives

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BG9E-r0-3a13accb9e4f3a33.html)**

- **Full Release Title:** Garfield and His Nine Lives (USA) (En,Fr,Es)
- **Game Code / Family:** `BG9E` / `BG9`
- **Release Key:** `BG9E-r0-3a13accb9e4f3a33`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BG9E-r0-3a13accb9e4f3a33-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x083bab40)
- **Button Sequence:** `LEFT, RIGHT, L, R, START, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007CBC` · **ROM Table Address:** `0x083bab40`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BG9E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BG9E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BG9E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1791` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,034,230 B (1010.0 KiB) (24.66%) | 2,167 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 28,020 B (27.4 KiB) (0.67%) | 1 |
| **Unknown** | 3,132,054 B (2.99 MiB) (74.67%) | 1,728 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,896 |
| **Coverage %** | **25.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,195 / 3,896 (56.34%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,438 · 543,105 B (530.4 KiB)) · `audio.logik-sample` (54 · 427,125 B (417.1 KiB)) · `gfx.gba-palette` (674 · 63,808 B (62.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0021A1F9` | 513,179 B (501.2 KiB) | `0.144` bits/B | 0 |
| `0x003BAB60` | 252,860 B (246.9 KiB) | `7.243` bits/B | 0 |
| `0x000F1334` | 127,424 B (124.4 KiB) | `7.047` bits/B | 0 |
| `0x000D42E8` | 115,212 B (112.5 KiB) | `5.709` bits/B | 0 |
| `0x000C0B24` | 79,780 B (77.9 KiB) | `3.989` bits/B | 0 |

- **Download Asset Map:** [`BG9E-r0-3a13accb9e4f3a33.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BG9E-r0-3a13accb9e4f3a33.asset-map.json.gz) (195,949 B (191.4 KiB))

```sh
gzip -dk BG9E-r0-3a13accb9e4f3a33.asset-map.json.gz && gbakit map verify rom.gba BG9E-r0-3a13accb9e4f3a33.asset-map.json
gbakit assets export rom.gba --asset-map BG9E-r0-3a13accb9e4f3a33.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`119` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `5` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `31` ROM pointer tables (`≥32` entries, `11` `≥200`) · `34` relative `u32` TOCs · `233` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
