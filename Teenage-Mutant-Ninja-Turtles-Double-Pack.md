# Teenage Mutant Ninja Turtles Double Pack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BT8E-r0-05267b1bdce75047.html)**

- **Full Release Title:** Teenage Mutant Ninja Turtles Double Pack (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `BT8E` / `BT8`
- **Release Key:** `BT8E-r0-05267b1bdce75047`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BT8E-r0-05267b1bdce75047-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08e0c584)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000790` · **ROM Table Address:** `0x08e0c584`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BT8E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BT8E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BT8E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1377` · RLE (`0x30`): `1` · Compressed Pointer Tables: `41` · SDK Save Tags: `EEPROM_V124`, `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 161,542 B (157.8 KiB) (0.96%) | 2,997 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 257 B (0.00%) | 1 |
| **Unknown** | 16,615,417 B (15.85 MiB) (99.04%) | 2,887 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,885 |
| **Coverage %** | **0.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,065 / 5,885 (52.08%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,985 · 129,600 B (126.6 KiB)) · `compress.bios-lz77` (10 · 24,390 B (23.8 KiB)) · `audio.m4a-song-table` (1 · 7,360 B (7.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00684058` | 9,944,743 B (9.48 MiB) | `5.973` bits/B | 8 |
| `0x002A36A0` | 4,058,360 B (3.87 MiB) | `6.000` bits/B | 0 |
| `0x00017090` | 102,388 B (100.0 KiB) | `6.499` bits/B | 0 |
| `0x00036CAC` | 78,372 B (76.5 KiB) | `6.626` bits/B | 0 |
| `0x002333C8` | 53,312 B (52.1 KiB) | `3.954` bits/B | 0 |

- **Download Asset Map:** [`BT8E-r0-05267b1bdce75047.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BT8E-r0-05267b1bdce75047.asset-map.json.gz) (334,825 B (327.0 KiB))

```sh
gzip -dk BT8E-r0-05267b1bdce75047.asset-map.json.gz && gbakit map verify rom.gba BT8E-r0-05267b1bdce75047.asset-map.json
gbakit assets export rom.gba --asset-map BT8E-r0-05267b1bdce75047.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`4,708` ASCII strings · `1` Shift-JIS runs · `3` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `137` ROM pointer tables (`≥32` entries, `43` `≥200`) · `73` relative `u32` TOCs · `342` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0xe0bba4`
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x7a40d4`, `0x7a46d4`, `0x7a4c28` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x7a52f0`, `0x7a5550`, `0x7a5704`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0687ce`, `0x1b620e`, `0x1b658e`, `0x1b690e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
