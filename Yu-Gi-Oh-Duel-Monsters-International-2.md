# Yu-Gi-Oh! Duel Monsters International 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYIJ-r0-93e28eb7f25bcf72.html)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters International 2 (Japan) (En,Ja)
- **Game Code / Family:** `BYIJ` / `BYI`
- **Release Key:** `BYIJ-r0-93e28eb7f25bcf72`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BYIJ-r0-93e28eb7f25bcf72-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08ee12b8)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03003A99` · **ROM Table Address:** `0x08ee12b8`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BYIJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BYIJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BYIJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `108` · RLE (`0x30`): `2` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,274,297 B (4.08 MiB) (25.48%) | 1,871 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,154,572 B (1.10 MiB) (6.88%) | 1 |
| **Unknown** | 11,348,347 B (10.82 MiB) (67.64%) | 1,817 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,689 |
| **Coverage %** | **32.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,802 / 3,689 (48.85%) | — |

- **Top Identified Formats:** `audio.konami-sample` (159 · 3,140,298 B (2.99 MiB)) · `compress.bios-lz77` (112 · 871,776 B (851.3 KiB)) · `gfx.gba-palette` (1,596 · 244,512 B (238.8 KiB)) · `compress.bios-rle` (2 · 16,245 B (15.9 KiB)) · `compress.bios-huffman` (1 · 1,274 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00754728` | 735,708 B (718.5 KiB) | `7.653` bits/B | 0 |
| `0x00572EBC` | 597,084 B (583.1 KiB) | `7.544` bits/B | 0 |
| `0x0047508C` | 585,364 B (571.6 KiB) | `7.714` bits/B | 0 |
| `0x0089E7DC` | 434,504 B (424.3 KiB) | `7.603` bits/B | 0 |
| `0x00838128` | 419,476 B (409.6 KiB) | `7.668` bits/B | 0 |

- **Download Asset Map:** [`BYIJ-r0-93e28eb7f25bcf72.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYIJ-r0-93e28eb7f25bcf72.asset-map.json.gz) (228,318 B (223.0 KiB))

```sh
gzip -dk BYIJ-r0-93e28eb7f25bcf72.asset-map.json.gz && gbakit map verify rom.gba BYIJ-r0-93e28eb7f25bcf72.asset-map.json
gbakit assets export rom.gba --asset-map BYIJ-r0-93e28eb7f25bcf72.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`14,814` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `82` ROM pointer tables (`≥32` entries, `7` `≥200`) · `277` relative `u32` TOCs · `207` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09a410`, `0x09a98c`, `0x102aa8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x114f10`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x018294`, `0x14022c`, `0x14068a`, `0x151e20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
