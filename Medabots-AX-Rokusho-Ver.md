# Medabots AX - Rokusho Ver.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AK9E-r0-c1d194d9ffc70306.html)**

- **Full Release Title:** Medabots AX - Rokusho Ver. (USA)
- **Game Code / Family:** `AK9E` / `AK9`
- **Release Key:** `AK9E-r0-c1d194d9ffc70306`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 64K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08093d78)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000019` · **ROM Table Address:** `0x08093d78`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AK9E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AK9E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AK9E_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`14` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `31` · Huffman `0x13`: `11` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `4` `≥200`) · `6` relative `u32` TOCs · `127` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000710`, `0x00078c`, `0x0007b4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ac0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09a224`, `0x0ce094`, `0x0f8ae6`, `0x0ff806`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
