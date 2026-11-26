# 2 in 1 - Asterix & Obelix - Bash Them All! + Asterix & Obelix XXL

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2AP-r0-c953d372c151d147.html)**

- **Full Release Title:** 2 in 1 - Asterix & Obelix - Bash Them All! + Asterix & Obelix XXL (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B2AP` / `B2A`
- **Release Key:** `B2AP-r0-c953d372c151d147`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2AP-r0-c953d372c151d147-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080771d6)
- **Button Sequence:** `DOWN, DOWN, UP, UP, L, L, R, R, LEFT, LEFT, RIGHT, RIGHT, R, R, L, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0203E472` · **ROM Table Address:** `0x080771d6`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B2AP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B2AP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B2AP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `401` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 602,146 B (588.0 KiB) (3.59%) | 1,668 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,924 B (15.6 KiB) (0.09%) | 1 |
| **Unknown** | 16,159,146 B (15.41 MiB) (96.32%) | 1,519 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,188 |
| **Coverage %** | **3.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,686 / 3,188 (52.89%) | — |

- **Top Identified Formats:** `audio.logik-sample` (41 · 268,848 B (262.5 KiB)) · `compress.bios-lz77` (32 · 229,778 B (224.4 KiB)) · `gfx.gba-palette` (1,594 · 103,328 B (100.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002EB600` | 12,148,269 B (11.59 MiB) | `5.682` bits/B | 0 |
| `0x00EC2E5D` | 1,282,927 B (1.22 MiB) | `6.576` bits/B | 0 |
| `0x00112D30` | 153,320 B (149.7 KiB) | `6.281` bits/B | 0 |
| `0x0029E314` | 137,060 B (133.8 KiB) | `3.563` bits/B | 0 |
| `0x002487F0` | 120,856 B (118.0 KiB) | `3.704` bits/B | 0 |

- **Download Asset Map:** [`B2AP-r0-c953d372c151d147.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2AP-r0-c953d372c151d147.asset-map.json.gz) (150,705 B (147.2 KiB))

```sh
gzip -dk B2AP-r0-c953d372c151d147.asset-map.json.gz && gbakit map verify rom.gba B2AP-r0-c953d372c151d147.asset-map.json
gbakit assets export rom.gba --asset-map B2AP-r0-c953d372c151d147.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`63` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `54` · Huffman `0x13`: `0` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `253` ROM pointer tables (`≥32` entries, `28` `≥200`) · `34` relative `u32` TOCs · `164` OAM metasprite hits · FourCC archives: `GBAMOD30`, `SARC`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `secret  
code`, `secret code`, `codice  
  segreto`, `codice segreto`, `contraseña`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03f364`, `0x03f608`, `0x03f8d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03f368`, `0x03f614`
- **GameCube Joybus:** RCNT mode literal `0x0000c000` (`0xC000` mode) at offset `0x56432c`
- **GameCube Joybus:** RCNT mode literal `0x0000c000` (`0xC000` mode) at offset `0x564398`
- **GameCube Joybus:** RCNT mode literal `0x0000c000` (`0xC000` mode) at offset `0x564404`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x094494`, `0x334778`, `0x33ce1e`, `0x3c9b08`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
