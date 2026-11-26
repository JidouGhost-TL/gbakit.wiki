# K-1 Pocket Grand Prix 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2OJ-r0-f6ae7dc77300ff68.html)**

- **Full Release Title:** K-1 Pocket Grand Prix 2 (Japan)
- **Game Code / Family:** `A2OJ` / `A2O`
- **Release Key:** `A2OJ-r0-f6ae7dc77300ff68`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2OJ-r0-f6ae7dc77300ff68-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x0812f084)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300000C` · **ROM Table Address:** `0x0812f084`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A2OJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A2OJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A2OJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `85` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 646,740 B (631.6 KiB) (7.71%) | 1,005 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 159,127 B (155.4 KiB) (1.90%) | 1 |
| **Unknown** | 7,582,741 B (7.23 MiB) (90.39%) | 992 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,998 |
| **Coverage %** | **9.61%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,027 / 1,998 (51.40%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (89 · 561,332 B (548.2 KiB)) · `gfx.gba-palette` (914 · 82,528 B (80.6 KiB)) · `audio.m4a-song-table` (1 · 2,688 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0008D880` | 333,552 B (325.7 KiB) | `7.018` bits/B | 0 |
| `0x00023F5C` | 238,520 B (232.9 KiB) | `6.765` bits/B | 8 |
| `0x00150D1C` | 237,988 B (232.4 KiB) | `1.543` bits/B | 0 |
| `0x0005E334` | 181,344 B (177.1 KiB) | `6.484` bits/B | 0 |
| `0x001058FC` | 137,672 B (134.4 KiB) | `6.904` bits/B | 0 |

- **Download Asset Map:** [`A2OJ-r0-f6ae7dc77300ff68.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2OJ-r0-f6ae7dc77300ff68.asset-map.json.gz) (116,405 B (113.7 KiB))

```sh
gzip -dk A2OJ-r0-f6ae7dc77300ff68.asset-map.json.gz && gbakit map verify rom.gba A2OJ-r0-f6ae7dc77300ff68.asset-map.json
gbakit assets export rom.gba --asset-map A2OJ-r0-f6ae7dc77300ff68.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings · `14` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `10` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `111` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002428`, `0x0024a8`, `0x0024d4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00283c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06a162`, `0x0a52b2`, `0x0a8d8c`, `0x0b12ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
