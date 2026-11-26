# Frogger Advance - The Great Quest

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFQE-r0-6fae7c351e2733f1.html)**

- **Full Release Title:** Frogger Advance - The Great Quest (USA)
- **Game Code / Family:** `AFQE` / `AFQ`
- **Release Key:** `AFQE-r0-6fae7c351e2733f1`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AFQE-r0-6fae7c351e2733f1-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Levels Unlocked & Invulnerability
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02003800`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Chime sound and level select screen unlocked

```sh
gbakit cheat verify AFQE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AFQE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AFQE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `25` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,238,779 B (1.18 MiB) (14.77%) | 957 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 196,420 B (191.8 KiB) (2.34%) | 1 |
| **Unknown** | 6,953,409 B (6.63 MiB) (82.89%) | 775 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,733 |
| **Coverage %** | **17.11%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,012 / 1,733 (58.40%) | — |

- **Top Identified Formats:** `audio.gax-sample` (122 · 736,567 B (719.3 KiB)) · `compress.bios-lz77` (24 · 374,092 B (365.3 KiB)) · `gfx.gba-palette` (809 · 127,648 B (124.7 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0046FAE8` | 482,912 B (471.6 KiB) | `7.821` bits/B | 0 |
| `0x00290020` | 409,612 B (400.0 KiB) | `3.783` bits/B | 0 |
| `0x00230028` | 247,800 B (242.0 KiB) | `4.155` bits/B | 0 |
| `0x005E007C` | 204,620 B (199.8 KiB) | `6.535` bits/B | 0 |
| `0x001B323C` | 183,752 B (179.4 KiB) | `4.395` bits/B | 0 |

- **Download Asset Map:** [`AFQE-r0-6fae7c351e2733f1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFQE-r0-6fae7c351e2733f1.asset-map.json.gz) (112,266 B (109.6 KiB))

```sh
gzip -dk AFQE-r0-6fae7c351e2733f1.asset-map.json.gz && gbakit map verify rom.gba AFQE-r0-6fae7c351e2733f1.asset-map.json
gbakit assets export rom.gba --asset-map AFQE-r0-6fae7c351e2733f1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`165` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `50` relative `u32` TOCs · `501` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b3d92`, `0x0b3da2`, `0x0b3e6a`, `0x0b3e72`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
