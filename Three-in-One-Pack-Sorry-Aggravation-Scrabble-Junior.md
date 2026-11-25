# Three-in-One Pack - Sorry! + Aggravation + Scrabble Junior

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B67E-r0-cd55d7088a3d4bb8.html)**

- **Full Release Title:** Three-in-One Pack - Sorry! + Aggravation + Scrabble Junior (USA)
- **Game Code / Family:** `B67E` / `B67`
- **Release Key:** `B67E-r0-cd55d7088a3d4bb8`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B67E-r0-cd55d7088a3d4bb8-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x082d70c8)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030036B1` · **ROM Table Address:** `0x082d70c8`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B67E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B67E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B67E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `11` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`10` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `2` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `15` relative `u32` TOCs · `156` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1dbfa2`, `0x2824ba`, `0x2c92f0`, `0x358da0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
