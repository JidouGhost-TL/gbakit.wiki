# Kaiketsu Zorori to Mahou no Yuuenchi - Ohimesama o Sukue!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKOJ-r0-a5f5189acb2e7ea5.html)**

- **Full Release Title:** Kaiketsu Zorori to Mahou no Yuuenchi - Ohimesama o Sukue! (Japan)
- **Game Code / Family:** `BKOJ` / `BKO`
- **Release Key:** `BKOJ-r0-a5f5189acb2e7ea5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKOJ-r0-a5f5189acb2e7ea5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080851d8)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, L, R, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000421` · **ROM Table Address:** `0x080851d8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BKOJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BKOJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BKOJ_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `37` · Huffman `0x13`: `11` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `80` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000520`, `0x0005a0`, `0x0005cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000934`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cb732`, `0x0dd18a`, `0x1101f2`, `0x178d2a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
