# Summon Night - Craft Sword Monogatari - Hajimari no Ishi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3CJ-r0-39bc4cf448106aa4.html)**

- **Full Release Title:** Summon Night - Craft Sword Monogatari - Hajimari no Ishi (Japan)
- **Game Code / Family:** `B3CJ` / `B3C`
- **Release Key:** `B3CJ-r0-39bc4cf448106aa4`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B3CJ-r0-39bc4cf448106aa4-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08bcb06c)
- **Button Sequence:** `B, A, R, LEFT, L, RIGHT, DOWN, B, UP, SELECT, B, B, B, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000223` · **ROM Table Address:** `0x08bcb06c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B3CJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B3CJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B3CJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2640` · RLE (`0x30`): `288` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 290,642 B (283.8 KiB) (0.87%) | 1,677 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 282,131 B (275.5 KiB) (0.84%) | 1 |
| **Unknown** | 32,981,659 B (31.45 MiB) (98.29%) | 1,613 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 3,291 |
| **Coverage %** | **1.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,729 / 3,291 (52.54%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,654 · 194,048 B (189.5 KiB)) · `compress.bios-huffman` (19 · 73,408 B (71.7 KiB)) · `audio.m4a-song-table` (1 · 14,632 B (14.3 KiB)) · `compress.bios-lz77` (2 · 8,362 B (8.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x01E22908` | 1,673,445 B (1.60 MiB) | `6.889` bits/B | 0 |
| `0x016B0720` | 428,252 B (418.2 KiB) | `7.206` bits/B | 0 |
| `0x01AD23B0` | 398,732 B (389.4 KiB) | `3.172` bits/B | 0 |
| `0x017A0948` | 397,120 B (387.8 KiB) | `7.262` bits/B | 0 |
| `0x008C7CFC` | 353,004 B (344.7 KiB) | `7.113` bits/B | 0 |

- **Download Asset Map:** [`B3CJ-r0-39bc4cf448106aa4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3CJ-r0-39bc4cf448106aa4.asset-map.json.gz) (216,137 B (211.1 KiB))

```sh
gzip -dk B3CJ-r0-39bc4cf448106aa4.asset-map.json.gz && gbakit map verify rom.gba B3CJ-r0-39bc4cf448106aa4.asset-map.json
gbakit assets export rom.gba --asset-map B3CJ-r0-39bc4cf448106aa4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`12` ASCII strings · `200` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `170` ROM pointer tables (`≥32` entries, `22` `≥200`) · `232` relative `u32` TOCs · `186` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0xbd58b0`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x014db4`, `0x014f08`, `0x0150c0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x014f20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f15fa`, `0x224b38`, `0x269280`, `0x273478`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
