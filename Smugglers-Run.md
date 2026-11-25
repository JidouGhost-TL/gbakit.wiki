# Smuggler's Run

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASGE-r0-6d6a5a5ec9f4b9df.html)**

- **Full Release Title:** Smuggler's Run (USA)
- **Game Code / Family:** `ASGE` / `ASG`
- **Release Key:** `ASGE-r0-6d6a5a5ec9f4b9df`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASGE-r0-6d6a5a5ec9f4b9df-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x085c418c)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002C64` · **ROM Table Address:** `0x085c418c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ASGE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASGE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASGE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `17` relative `u32` TOCs · `170` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x54ee92`, `0x556df8`, `0x56889c`, `0x56f596`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
