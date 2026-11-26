# Smuggler's Run

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASGE-r0-6d6a5a5ec9f4b9df.html)**

- **Full Release Title:** Smuggler's Run (USA)
- **Game Code / Family:** `ASGE` / `ASG`
- **Release Key:** `ASGE-r0-6d6a5a5ec9f4b9df`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASGE-r0-6d6a5a5ec9f4b9df-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x085c418c)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002C64` · **ROM Table Address:** `0x085c418c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ASGE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASGE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASGE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,177,191 B (1.12 MiB) (14.03%) | 1,619 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,272,187 B (2.17 MiB) (27.09%) | 1 |
| **Unknown** | 4,939,230 B (4.71 MiB) (58.88%) | 1,565 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,185 |
| **Coverage %** | **41.12%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,658 / 3,185 (52.06%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,612 · 744,704 B (727.2 KiB)) · `audio.krawall-sample` (6 · 432,295 B (422.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001FA9C0` | 592,320 B (578.4 KiB) | `2.199` bits/B | 1 |
| `0x000A55A0` | 376,176 B (367.4 KiB) | `3.028` bits/B | 1 |
| `0x004D2358` | 359,200 B (350.8 KiB) | `6.267` bits/B | 0 |
| `0x005642E4` | 310,616 B (303.3 KiB) | `7.155` bits/B | 0 |
| `0x001BAC87` | 231,769 B (226.3 KiB) | `2.345` bits/B | 0 |

- **Download Asset Map:** [`ASGE-r0-6d6a5a5ec9f4b9df.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASGE-r0-6d6a5a5ec9f4b9df.asset-map.json.gz) (191,575 B (187.1 KiB))

```sh
gzip -dk ASGE-r0-6d6a5a5ec9f4b9df.asset-map.json.gz && gbakit map verify rom.gba ASGE-r0-6d6a5a5ec9f4b9df.asset-map.json
gbakit assets export rom.gba --asset-map ASGE-r0-6d6a5a5ec9f4b9df.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `17` relative `u32` TOCs · `170` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x54ee92`, `0x556df8`, `0x56889c`, `0x56f596`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
