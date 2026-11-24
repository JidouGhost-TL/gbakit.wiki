# Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AK2E-r0-768d6dd7cc704596.html)** · **[Save Format Map](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero-Save-map)**

- **Full Release Title:** Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero (USA)
- **Game Code / Family:** `AK2E` / `AK2`
- **Release Key:** `AK2E-r0-768d6dd7cc704596`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AK2E-r0-768d6dd7cc704596-boot.png) ![Loaded](screenshots/AK2E-r0-768d6dd7cc704596-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08cb2810)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, L, R, UP, RIGHT, R, L, B, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000064` · **ROM Table Address:** `0x08cb2810`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AK2E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AK2E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AK2E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ultimate Muscle - The Kinnikuman Legacy - The Path of the Superhero Save Map](Ultimate-Muscle-The-Kinnikuman-Legacy-The-Path-of-the-Superhero-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ultimate-muscle-the-kinnikuman-legacy-the-path-of-the-superhero/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `155` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,936` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `6` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `6` `≥200`) · `19` relative `u32` TOCs · `283` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0xd0fdce`, `0xd19df4`, `0xd40136`, `0xd62468`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
