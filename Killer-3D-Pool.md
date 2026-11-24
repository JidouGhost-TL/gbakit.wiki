# Killer 3D Pool

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3LE-r0-735870bba14766a5.html)**

- **Full Release Title:** Killer 3D Pool (USA)
- **Game Code / Family:** `B3LE` / `B3L`
- **Release Key:** `B3LE-r0-735870bba14766a5`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B3LE-r0-735870bba14766a5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080b2bb8)
- **Button Sequence:** `RIGHT, A, LEFT, A, LEFT, A, RIGHT, B, RIGHT, START, RIGHT, B, RIGHT, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001690` · **ROM Table Address:** `0x080b2bb8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B3LE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B3LE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B3LE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `278` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00da04`, `0x00db94`, `0x00dd58` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00dd50`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07cf9a`, `0x082928`, `0x08b754`, `0x0a0ad4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
