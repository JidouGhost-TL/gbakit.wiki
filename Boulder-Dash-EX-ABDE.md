# Boulder Dash EX

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABDE-r0-ffaabce2401a54dc.html)**

- **Full Release Title:** Boulder Dash EX (USA)
- **Game Code / Family:** `ABDE` / `ABD`
- **Release Key:** `ABDE-r0-ffaabce2401a54dc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080919fc)
- **Button Sequence:** `DOWN, RIGHT, A, B, SELECT, START, LEFT, UP, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000C8C` · **ROM Table Address:** `0x080919fc`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ABDE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ABDE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ABDE_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,129` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `6` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `113` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05b0e0`, `0x05b6cc`, `0x05dfb8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05e514`, `0x05e67c`, `0x05e6e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05ef9e`, `0x1f367e`, `0x20181e`, `0x235d74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
