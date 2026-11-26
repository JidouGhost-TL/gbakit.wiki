# Wolfenstein 3D

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWOE-r0-b7d5fdbffd307e76.html)**

- **Full Release Title:** Wolfenstein 3D (USA, Europe)
- **Game Code / Family:** `AWOE` / `AWO`
- **Release Key:** `AWOE-r0-b7d5fdbffd307e76`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AWOE-r0-b7d5fdbffd307e76-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Level Warp / God Mode & Full Arsenal
- **Button Sequence:** `RIGHT, LEFT, UP, DOWN, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02004000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Gun reload sound chime and Level Select warp menu unlocked

```sh
gbakit cheat verify AW3E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AW3E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AW3E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 74,288 B (72.5 KiB) (0.89%) | 1,001 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 186 B (0.00%) | 1 |
| **Unknown** | 8,314,134 B (7.93 MiB) (99.11%) | 979 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,981 |
| **Coverage %** | **0.89%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,009 / 1,981 (50.93%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (999 · 72,288 B (70.6 KiB)) · `audio.m4a-song-table` (1 · 1,808 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00200C8C` | 1,789,440 B (1.71 MiB) | `2.103` bits/B | 0 |
| `0x00091D44` | 454,600 B (443.9 KiB) | `2.050` bits/B | 0 |
| `0x0074A494` | 302,716 B (295.6 KiB) | `6.023` bits/B | 1 |
| `0x004A0144` | 241,432 B (235.8 KiB) | `7.499` bits/B | 0 |
| `0x000386E0` | 227,096 B (221.8 KiB) | `2.232` bits/B | 0 |

- **Download Asset Map:** [`AWOE-r0-b7d5fdbffd307e76.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWOE-r0-b7d5fdbffd307e76.asset-map.json.gz) (113,158 B (110.5 KiB))

```sh
gzip -dk AWOE-r0-b7d5fdbffd307e76.asset-map.json.gz && gbakit map verify rom.gba AWOE-r0-b7d5fdbffd307e76.asset-map.json
gbakit assets export rom.gba --asset-map AWOE-r0-b7d5fdbffd307e76.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`4,783` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `4` `≥200`) · `159` relative `u32` TOCs · `381` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x460dc0`, `0x4d102e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
