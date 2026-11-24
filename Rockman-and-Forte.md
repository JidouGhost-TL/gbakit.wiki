# Rockman & Forte

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFCJ-r0-1065d6e3945cfb37.html)** · **[Save Format Map](Rockman-and-Forte-Save-map)**

- **Full Release Title:** Rockman & Forte (Japan)
- **Game Code / Family:** `AFCJ` / `AFC`
- **Release Key:** `AFCJ-r0-1065d6e3945cfb37`
- **Engine / SDK Community:** `comm-062`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AFCJ-r0-1065d6e3945cfb37-boot.png) ![Loaded](screenshots/AFCJ-r0-1065d6e3945cfb37-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x084ef198)
- **Button Sequence:** `B, START, DOWN, A, SELECT, START, DOWN, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007E9D` · **ROM Table Address:** `0x084ef198`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AFCJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AFCJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AFCJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rockman & Forte Save Map](Rockman-and-Forte-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rockman-and-forte/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `8` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `223` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15f914`, `0x199ccc`, `0x19e610`, `0x1a3086`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
