# Yu-Gi-Oh! - 7 Trials to Glory - World Championship Tournament 2005

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BY7E-r0-321ac103afa7c647.html)**

- **Full Release Title:** Yu-Gi-Oh! - 7 Trials to Glory - World Championship Tournament 2005 (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BY7E` / `BY7`
- **Release Key:** `BY7E-r0-321ac103afa7c647`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BY7E-r0-321ac103afa7c647-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08f2f384)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03004CCF` · **ROM Table Address:** `0x08f2f384`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BY7E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BY7E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BY7E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `108` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,321,074 B (4.12 MiB) (25.76%) | 2,745 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 834,880 B (815.3 KiB) (4.98%) | 1 |
| **Unknown** | 11,621,262 B (11.08 MiB) (69.27%) | 2,674 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,420 |
| **Coverage %** | **30.73%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,675 / 5,420 (49.35%) | — |

- **Top Identified Formats:** `audio.konami-sample` (159 · 3,140,298 B (2.99 MiB)) · `compress.bios-lz77` (112 · 871,776 B (851.3 KiB)) · `gfx.gba-palette` (2,471 · 282,112 B (275.5 KiB)) · `compress.bios-huffman` (1 · 16,698 B (16.3 KiB)) · `compress.bios-rle` (1 · 9,998 B (9.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00723728` | 1,019,420 B (995.5 KiB) | `7.637` bits/B | 0 |
| `0x00577AAC` | 724,368 B (707.4 KiB) | `7.538` bits/B | 0 |
| `0x00477C90` | 607,472 B (593.2 KiB) | `7.706` bits/B | 0 |
| `0x00886918` | 368,104 B (359.5 KiB) | `7.569` bits/B | 0 |
| `0x006D0AD8` | 338,992 B (331.0 KiB) | `7.525` bits/B | 0 |

- **Download Asset Map:** [`BY7E-r0-321ac103afa7c647.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BY7E-r0-321ac103afa7c647.asset-map.json.gz) (329,976 B (322.2 KiB))

```sh
gzip -dk BY7E-r0-321ac103afa7c647.asset-map.json.gz && gbakit map verify rom.gba BY7E-r0-321ac103afa7c647.asset-map.json
gbakit assets export rom.gba --asset-map BY7E-r0-321ac103afa7c647.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`20,476` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `82` ROM pointer tables (`≥32` entries, `7` `≥200`) · `277` relative `u32` TOCs · `217` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09a8a4`, `0x09ae20`, `0x104d5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x11738c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x018294`, `0x14294c`, `0x142daa`, `0x154540`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
