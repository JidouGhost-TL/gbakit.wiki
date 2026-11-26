# Medabots AX - Metabee Ver.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AK8E-r0-7560329757ded622.html)**

- **Full Release Title:** Medabots AX - Metabee Ver. (USA)
- **Game Code / Family:** `AK8E` / `AK8`
- **Release Key:** `AK8E-r0-7560329757ded622`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AK8E-r0-7560329757ded622-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08093d18)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000019` · **ROM Table Address:** `0x08093d18`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AK8E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AK8E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AK8E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `636` · RLE (`0x30`): `7` · Compressed Pointer Tables: `11` · SDK Save Tags: `EEPROM_V122`, `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 557,349 B (544.3 KiB) (6.64%) | 1,539 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,429,068 B (1.36 MiB) (17.04%) | 1 |
| **Unknown** | 6,402,191 B (6.11 MiB) (76.32%) | 1,252 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,792 |
| **Coverage %** | **23.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,606 / 2,792 (57.52%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (680 · 350,596 B (342.4 KiB)) · `gfx.gba-palette` (850 · 140,960 B (137.7 KiB)) · `compress.bios-rle` (8 · 65,601 B (64.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0053A63C` | 716,256 B (699.5 KiB) | `2.674` bits/B | 0 |
| `0x002D084C` | 278,632 B (272.1 KiB) | `6.866` bits/B | 0 |
| `0x0028304C` | 264,388 B (258.2 KiB) | `7.222` bits/B | 0 |
| `0x0014C6D0` | 248,768 B (242.9 KiB) | `6.900` bits/B | 0 |
| `0x00504E3C` | 219,104 B (214.0 KiB) | `2.613` bits/B | 0 |

- **Download Asset Map:** [`AK8E-r0-7560329757ded622.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AK8E-r0-7560329757ded622.asset-map.json.gz) (139,226 B (136.0 KiB))

```sh
gzip -dk AK8E-r0-7560329757ded622.asset-map.json.gz && gbakit map verify rom.gba AK8E-r0-7560329757ded622.asset-map.json
gbakit assets export rom.gba --asset-map AK8E-r0-7560329757ded622.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`14` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `31` · Huffman `0x13`: `11` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `4` `≥200`) · `6` relative `u32` TOCs · `146` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000710`, `0x00078c`, `0x0007b4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ac0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09a1c4`, `0x0ce034`, `0x0f8a86`, `0x0ff7a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
