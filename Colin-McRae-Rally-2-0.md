# Colin McRae Rally 2.0

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACME-r0-6fc48562ddfdc329.html)**

- **Full Release Title:** Colin McRae Rally 2.0 (USA) (En,Fr,De)
- **Game Code / Family:** `ACME` / `ACM`
- **Release Key:** `ACME-r0-6fc48562ddfdc329`
- **Engine / SDK Community:** `comm-070`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACME-r0-6fc48562ddfdc329-boot.png) ![Live VRAM Tiles](screenshots/ACME-r0-6fc48562ddfdc329-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081e1f24)
- **Button Sequence:** `LEFT, RIGHT, A, B, R, UP, DOWN, L, LEFT, RIGHT, A, B, DOWN, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000ED8` · **ROM Table Address:** `0x081e1f24`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ACME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ACME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ACME_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `203` · RLE (`0x30`): `4` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1110` non-zero tiles · `8` active palettes · VRAM ROM matches: `0/142` · PRAM ROM matches: `0/1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`32` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `10` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `70` ROM pointer tables (`≥32` entries, `7` `≥200`) · `131` relative `u32` TOCs · `261` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0014c4`, `0x001544`, `0x0017fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0015c0`, `0x001624`, `0x001694`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10b8ba`, `0x110b4c`, `0x1407ee`, `0x1a30c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
