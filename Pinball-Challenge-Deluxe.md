# Pinball Challenge Deluxe

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APLP-r0-459aa49b369e4f72.html)** · **[Save Format Map](Pinball-Challenge-Deluxe-Save-map)**

- **Full Release Title:** Pinball Challenge Deluxe (Europe)
- **Game Code / Family:** `APLP` / `APL`
- **Release Key:** `APLP-r0-459aa49b369e4f72`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/APLP-r0-459aa49b369e4f72-boot.png) ![Loaded](screenshots/APLP-r0-459aa49b369e4f72-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pinball Challenge Deluxe Save Map](Pinball-Challenge-Deluxe-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pinball-challenge-deluxe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `91` · Huffman `0x13`: `9` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `0` `≥200`) · `290` relative `u32` TOCs · `794` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05bd08`, `0x13bbca`, `0x1c1d38`, `0x1c37e6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
