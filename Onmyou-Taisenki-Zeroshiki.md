# Onmyou Taisenki - Zeroshiki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BITJ-r0-8f2fbdaa5dbad71f.html)**

- **Full Release Title:** Onmyou Taisenki - Zeroshiki (Japan)
- **Game Code / Family:** `BITJ` / `BIT`
- **Release Key:** `BITJ-r0-8f2fbdaa5dbad71f`
- **Engine / SDK Community:** `comm-059`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BITJ-r0-8f2fbdaa5dbad71f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0812490c)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030047EC` · **ROM Table Address:** `0x0812490c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BITJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BITJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BITJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1671` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`5` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `227` ROM pointer tables (`≥32` entries, `35` `≥200`) · `10` relative `u32` TOCs · `236` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003888`, `0x003908`, `0x003934` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x003ca8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x296f06`, `0x2a41f2`, `0x50ca28`, `0x59752e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
