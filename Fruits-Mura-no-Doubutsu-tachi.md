# Fruits Mura no Doubutsu-tachi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFDJ-r0-49fe94ecc6e0f4a4.html)**

- **Full Release Title:** Fruits Mura no Doubutsu-tachi (Japan)
- **Game Code / Family:** `BFDJ` / `BFD`
- **Release Key:** `BFDJ-r0-49fe94ecc6e0f4a4`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BFDJ-r0-49fe94ecc6e0f4a4-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0829dd90)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300101D` · **ROM Table Address:** `0x0829dd90`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFDJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BFDJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BFDJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`15` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `3` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `113` ROM pointer tables (`≥32` entries, `14` `≥200`) · `3` relative `u32` TOCs · `253` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0133dc`, `0x0209a4`, `0x020a20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x020c60`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
