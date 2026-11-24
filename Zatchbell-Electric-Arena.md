# Zatchbell! - Electric Arena

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4GE-r0-64f09e7100c57340.html)** · **[Save Format Map](Zatchbell-Electric-Arena-Save-map)**

- **Full Release Title:** Zatchbell! - Electric Arena (USA)
- **Game Code / Family:** `A4GE` / `A4G`
- **Release Key:** `A4GE-r0-64f09e7100c57340`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4GE-r0-64f09e7100c57340-boot.png) ![Loaded](screenshots/A4GE-r0-64f09e7100c57340-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0845ae62)
- **Button Sequence:** `UP, L, R, DOWN, L, R, L, LEFT, RIGHT, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0200093C` · **ROM Table Address:** `0x0845ae62`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A4GE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A4GE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A4GE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zatchbell! - Electric Arena Save Map](Zatchbell-Electric-Arena-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zatchbell-electric-arena/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `33` · RLE (`0x30`): `56` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`615` ASCII strings · `22` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `4` `≥200`) · `69` relative `u32` TOCs · `365` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0006f4`, `0x00073c`, `0x000990` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ab0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18158c`, `0x1817d0`, `0x1f8a94`, `0x208ede`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
