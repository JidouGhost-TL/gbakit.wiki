# Doraemon - Dokodemo Walker

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADPJ-r0-0b346b4e13f1f649.html)**

- **Full Release Title:** Doraemon - Dokodemo Walker (Japan)
- **Game Code / Family:** `ADPJ` / `ADP`
- **Release Key:** `ADPJ-r0-0b346b4e13f1f649`
- **Engine / SDK Community:** `comm-054`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ADPJ-r0-0b346b4e13f1f649-boot.png) ![Live VRAM Tiles](screenshots/ADPJ-r0-0b346b4e13f1f649-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08051978)
- **Button Sequence:** `B, SELECT, START, RIGHT, A, B, SELECT, START, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000001` · **ROM Table Address:** `0x08051978`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ADPJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ADPJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ADPJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1217` non-zero tiles · `12` active palettes · VRAM ROM matches: `144/157` · PRAM ROM matches: `1/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `19` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `1` `≥200`) · `9` relative `u32` TOCs · `214` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x029c94`, `0x029d10`, `0x029d3c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02a0a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ab0a6`, `0x114fb4`, `0x115418`, `0x12a4ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
