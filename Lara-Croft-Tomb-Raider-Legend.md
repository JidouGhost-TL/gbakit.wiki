# Lara Croft Tomb Raider - Legend

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BL8E-r0-6b7bececb3a290ff.html)** · **[Save Format Map](Lara-Croft-Tomb-Raider-Legend-Save-map)**

- **Full Release Title:** Lara Croft Tomb Raider - Legend (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `BL8E` / `BL8`
- **Release Key:** `BL8E-r0-6b7bececb3a290ff`
- **Engine / SDK Community:** `comm-025`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BL8E-r0-6b7bececb3a290ff-boot.png) ![Loaded](screenshots/BL8E-r0-6b7bececb3a290ff-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0827ecfc)
- **Button Sequence:** `B, R, B, A, DOWN, DOWN, A, B, DOWN, R, UP, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000140` · **ROM Table Address:** `0x0827ecfc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BL8E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BL8E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BL8E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lara Croft Tomb Raider - Legend Save Map](Lara-Croft-Tomb-Raider-Legend-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lara-croft-tomb-raider-legend/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 251,806 B (245.9 KiB) (3.00%) | 2,426 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,196 B (3.1 KiB) (0.04%) | 1 |
| **Unknown** | 8,133,606 B (7.76 MiB) (96.96%) | 2,307 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,734 |
| **Coverage %** | **3.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,541 / 4,734 (53.68%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,414 · 208,768 B (203.9 KiB)) · `compress.bios-huffman` (10 · 41,086 B (40.1 KiB)) · `audio.m4a-song-table` (1 · 1,760 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00180130` | 645,368 B (630.2 KiB) | `7.979` bits/B | 1 |
| `0x000A0F34` | 328,156 B (320.5 KiB) | `7.482` bits/B | 0 |
| `0x0054D154` | 292,792 B (285.9 KiB) | `7.994` bits/B | 0 |
| `0x004FD1BC` | 252,152 B (246.2 KiB) | `7.990` bits/B | 0 |
| `0x006F3EC0` | 220,548 B (215.4 KiB) | `7.986` bits/B | 0 |

- **Download Asset Map:** [`BL8E-r0-6b7bececb3a290ff.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BL8E-r0-6b7bececb3a290ff.asset-map.json.gz) (288,100 B (281.3 KiB))

```sh
gzip -dk BL8E-r0-6b7bececb3a290ff.asset-map.json.gz && gbakit map verify rom.gba BL8E-r0-6b7bececb3a290ff.asset-map.json
gbakit assets export rom.gba --asset-map BL8E-r0-6b7bececb3a290ff.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,045` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `6` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `0` `≥200`) · `41` relative `u32` TOCs · `147` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `cheat code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x096b4c`, `0x0e8d20`, `0x0e940e`, `0x0fbe9e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
