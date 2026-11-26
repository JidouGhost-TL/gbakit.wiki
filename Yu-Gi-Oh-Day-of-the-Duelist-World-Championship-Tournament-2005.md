# Yu-Gi-Oh! - Day of the Duelist - World Championship Tournament 2005

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYOP-r0-a8d26ade772b03c5.html)**

- **Full Release Title:** Yu-Gi-Oh! - Day of the Duelist - World Championship Tournament 2005 (Europe) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BYOP` / `BYO`
- **Release Key:** `BYOP-r0-a8d26ade772b03c5`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BYOP-r0-a8d26ade772b03c5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08f315f4)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03004CCF` · **ROM Table Address:** `0x08f315f4`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BYOP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BYOP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BYOP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `108` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,321,650 B (4.12 MiB) (25.76%) | 2,725 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 826,064 B (806.7 KiB) (4.92%) | 1 |
| **Unknown** | 11,629,502 B (11.09 MiB) (69.32%) | 2,650 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,376 |
| **Coverage %** | **30.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,651 / 5,376 (49.31%) | — |

- **Top Identified Formats:** `audio.konami-sample` (159 · 3,140,298 B (2.99 MiB)) · `compress.bios-lz77` (112 · 871,776 B (851.3 KiB)) · `gfx.gba-palette` (2,451 · 282,432 B (275.8 KiB)) · `compress.bios-huffman` (1 · 16,954 B (16.6 KiB)) · `compress.bios-rle` (1 · 9,998 B (9.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0073C428` | 988,752 B (965.6 KiB) | `7.655` bits/B | 0 |
| `0x00477C90` | 596,380 B (582.4 KiB) | `7.709` bits/B | 0 |
| `0x006A36A8` | 532,368 B (519.9 KiB) | `7.522` bits/B | 0 |
| `0x0057D960` | 470,448 B (459.4 KiB) | `7.541` bits/B | 0 |
| `0x00641154` | 402,740 B (393.3 KiB) | `7.554` bits/B | 0 |

- **Download Asset Map:** [`BYOP-r0-a8d26ade772b03c5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYOP-r0-a8d26ade772b03c5.asset-map.json.gz) (327,969 B (320.3 KiB))

```sh
gzip -dk BYOP-r0-a8d26ade772b03c5.asset-map.json.gz && gbakit map verify rom.gba BYOP-r0-a8d26ade772b03c5.asset-map.json
gbakit assets export rom.gba --asset-map BYOP-r0-a8d26ade772b03c5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`20,483` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `83` ROM pointer tables (`≥32` entries, `7` `≥200`) · `277` relative `u32` TOCs · `223` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09a8ac`, `0x09ae28`, `0x104d80` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1173a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x018294`, `0x1428cc`, `0x142d2a`, `0x1544c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
