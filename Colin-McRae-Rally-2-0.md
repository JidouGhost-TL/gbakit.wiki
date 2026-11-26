# Colin McRae Rally 2.0

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACME-r0-6fc48562ddfdc329.html)**

- **Full Release Title:** Colin McRae Rally 2.0 (USA) (En,Fr,De)
- **Game Code / Family:** `ACME` / `ACM`
- **Release Key:** `ACME-r0-6fc48562ddfdc329`
- **Engine / SDK Community:** `comm-070`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACME-r0-6fc48562ddfdc329-boot.png) ![Live VRAM Tiles](screenshots/ACME-r0-6fc48562ddfdc329-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081e1f24)
- **Button Sequence:** `LEFT, RIGHT, A, B, R, UP, DOWN, L, LEFT, RIGHT, A, B, DOWN, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000ED8` · **ROM Table Address:** `0x081e1f24`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ACME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ACME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ACME_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `203` · RLE (`0x30`): `4` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1110` non-zero tiles · `8` active palettes · VRAM ROM matches: `0/142` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,020,687 B (996.8 KiB) (24.34%) | 1,383 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 254,856 B (248.9 KiB) (6.08%) | 1 |
| **Unknown** | 2,918,761 B (2.78 MiB) (69.59%) | 1,219 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,603 |
| **Coverage %** | **30.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,437 / 2,603 (55.21%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (202 · 690,895 B (674.7 KiB)) · `gfx.gba-palette` (1,180 · 329,600 B (321.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000292D8` | 772,772 B (754.7 KiB) | `5.630` bits/B | 0 |
| `0x0034A0C4` | 490,420 B (478.9 KiB) | `6.386` bits/B | 0 |
| `0x000F1438` | 111,104 B (108.5 KiB) | `4.943` bits/B | 0 |
| `0x001BED06` | 106,146 B (103.7 KiB) | `0.395` bits/B | 0 |
| `0x000122D8` | 55,072 B (53.8 KiB) | `6.548` bits/B | 0 |

- **Download Asset Map:** [`ACME-r0-6fc48562ddfdc329.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ACME-r0-6fc48562ddfdc329.asset-map.json.gz) (163,443 B (159.6 KiB))

```sh
gzip -dk ACME-r0-6fc48562ddfdc329.asset-map.json.gz && gbakit map verify rom.gba ACME-r0-6fc48562ddfdc329.asset-map.json
gbakit assets export rom.gba --asset-map ACME-r0-6fc48562ddfdc329.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`32` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `10` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `70` ROM pointer tables (`≥32` entries, `7` `≥200`) · `131` relative `u32` TOCs · `261` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0014c4`, `0x001544`, `0x0017fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0015c0`, `0x001624`, `0x001694`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10b8ba`, `0x110b4c`, `0x1407ee`, `0x1a30c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
