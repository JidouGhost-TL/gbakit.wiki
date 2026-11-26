# Super Robot Taisen D

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6SJ-r0-12b706b637a6504c.html)**

- **Full Release Title:** Super Robot Taisen D (Japan)
- **Game Code / Family:** `A6SJ` / `A6S`
- **Release Key:** `A6SJ-r0-12b706b637a6504c`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A6SJ-r0-12b706b637a6504c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08081e38)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000014` · **ROM Table Address:** `0x08081e38`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A6SJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A6SJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A6SJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,817,672 B (2.69 MiB) (33.59%) | 3,724 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 6,860 B (6.7 KiB) (0.08%) | 1 |
| **Unknown** | 5,564,076 B (5.31 MiB) (66.33%) | 2,381 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 6,106 |
| **Coverage %** | **33.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 712 / 6,106 (11.66%) | — |

- **Top Identified Formats:** `studio.plt-engine` (3,041 · 2,781,736 B (2.65 MiB)) · `gfx.gba-palette` (682 · 35,744 B (34.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00710710` | 973,780 B (951.0 KiB) | `7.171` bits/B | 0 |
| `0x00150A14` | 455,928 B (445.2 KiB) | `6.300` bits/B | 0 |
| `0x00120DBC` | 192,820 B (188.3 KiB) | `5.712` bits/B | 0 |
| `0x001C0020` | 134,432 B (131.3 KiB) | `7.142` bits/B | 0 |
| `0x00248E04` | 94,104 B (91.9 KiB) | `7.344` bits/B | 0 |

- **Download Asset Map:** [`A6SJ-r0-12b706b637a6504c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A6SJ-r0-12b706b637a6504c.asset-map.json.gz) (350,510 B (342.3 KiB))

```sh
gzip -dk A6SJ-r0-12b706b637a6504c.asset-map.json.gz && gbakit map verify rom.gba A6SJ-r0-12b706b637a6504c.asset-map.json
gbakit assets export rom.gba --asset-map A6SJ-r0-12b706b637a6504c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `11` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `6` `≥200`) · `266` relative `u32` TOCs · `284` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18ec4a`, `0x1a218e`, `0x1a2676`, `0x1a577e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
