# Tokimeki Yume Series 1 - Ohanaya-san ni Narou!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AF7J-r0-86ac0d657d7b526d.html)**

- **Full Release Title:** Tokimeki Yume Series 1 - Ohanaya-san ni Narou! (Japan)
- **Game Code / Family:** `AF7J` / `AF7`
- **Release Key:** `AF7J-r0-86ac0d657d7b526d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AF7J-r0-86ac0d657d7b526d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080e9370)
- **Button Sequence:** `A, B, UP, DOWN, RIGHT, LEFT, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000208` · **ROM Table Address:** `0x080e9370`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AF7J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AF7J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AF7J_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `276` · RLE (`0x30`): `0` · Compressed Pointer Tables: `13` · SDK Save Tags: `EEPROM_V122`, `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`24` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `8` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `8` `≥200`) · `2` relative `u32` TOCs · `190` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002540`, `0x0025a8`, `0x0025d4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002948`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x141df6`, `0x1f0842`, `0x268334`, `0x2af4ba`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
