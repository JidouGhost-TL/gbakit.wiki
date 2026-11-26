# Mighty Beanz - Pocket Puzzles

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMBE-r0-004d2bf5b7cecb6d.html)**

- **Full Release Title:** Mighty Beanz - Pocket Puzzles (USA)
- **Game Code / Family:** `BMBE` / `BMB`
- **Release Key:** `BMBE-r0-004d2bf5b7cecb6d`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BMBE-r0-004d2bf5b7cecb6d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x083f53a0)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000210` · **ROM Table Address:** `0x083f53a0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BMBE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BMBE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BMBE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,242,950 B (1.19 MiB) (29.63%) | 193 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 2,951,354 B (2.81 MiB) (70.37%) | 113 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 306 |
| **Coverage %** | **29.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 211 / 306 (68.95%) | — |

- **Top Identified Formats:** `audio.gax-sample` (74 · 1,217,134 B (1.16 MiB)) · `gfx.gba-palette` (117 · 25,344 B (24.8 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001ED3A0` | 852,472 B (832.5 KiB) | `0.001` bits/B | 0 |
| `0x000D1640` | 391,508 B (382.3 KiB) | `4.727` bits/B | 0 |
| `0x0008D944` | 277,724 B (271.2 KiB) | `4.599` bits/B | 0 |
| `0x00060704` | 184,864 B (180.5 KiB) | `3.834` bits/B | 0 |
| `0x00040200` | 131,844 B (128.8 KiB) | `4.415` bits/B | 0 |

- **Download Asset Map:** [`BMBE-r0-004d2bf5b7cecb6d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMBE-r0-004d2bf5b7cecb6d.asset-map.json.gz) (20,614 B (20.1 KiB))

```sh
gzip -dk BMBE-r0-004d2bf5b7cecb6d.asset-map.json.gz && gbakit map verify rom.gba BMBE-r0-004d2bf5b7cecb6d.asset-map.json
gbakit assets export rom.gba --asset-map BMBE-r0-004d2bf5b7cecb6d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`65` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `44` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `194` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00cf54`, `0x00d114`, `0x00d17c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00d518`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
