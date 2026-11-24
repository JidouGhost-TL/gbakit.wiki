# Zero One SP

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZOJ-r0-662c5efba869d9d3.html)**

- **Full Release Title:** Zero One SP (Japan)
- **Game Code / Family:** `BZOJ` / `BZO`
- **Release Key:** `BZOJ-r0-662c5efba869d9d3`
- **Engine / SDK Community:** `comm-055`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BZOJ-r0-662c5efba869d9d3-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x083b02a6)
- **Button Sequence:** `UP, RIGHT, DOWN, LEFT, A, B, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000008` · **ROM Table Address:** `0x083b02a6`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BZOJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BZOJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BZOJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `886` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`5` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `5` `≥200`) · `9` relative `u32` TOCs · `169` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x120c64`, `0x202926`, `0x250174`, `0x25194e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
