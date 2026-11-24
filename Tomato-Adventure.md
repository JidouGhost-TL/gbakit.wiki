# Tomato Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGLJ-r0-0d44380a3eed065b.html)**

- **Full Release Title:** Tomato Adventure (Japan)
- **Game Code / Family:** `AGLJ` / `AGL`
- **Release Key:** `AGLJ-r0-0d44380a3eed065b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AGLJ-r0-0d44380a3eed065b-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08454b9c)
- **Button Sequence:** `A, SELECT, B, SELECT, A, SELECT, B, SELECT, A, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03005086` · **ROM Table Address:** `0x08454b9c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AGLJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AGLJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AGLJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `622` · RLE (`0x30`): `364` · Compressed Pointer Tables: `10` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`52` ASCII strings · `88` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `9` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `104` ROM pointer tables (`≥32` entries, `10` `≥200`) · `36` relative `u32` TOCs · `628` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16e1ba`, `0x208e44`, `0x20beb8`, `0x21e050`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
