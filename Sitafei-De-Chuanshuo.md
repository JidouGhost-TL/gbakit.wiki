# Sitafei De Chuanshuo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASTC-r0-3a097b1fdcb6d688.html)** · **[Save Format Map](Sitafei-De-Chuanshuo-Save-map)**

- **Full Release Title:** Sitafei De Chuanshuo (China) (Proto)
- **Game Code / Family:** `ASTC` / `AST`
- **Release Key:** `ASTC-r0-3a097b1fdcb6d688`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ASTC-r0-3a097b1fdcb6d688-boot.png) ![Loaded](screenshots/ASTC-r0-3a097b1fdcb6d688-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sitafei De Chuanshuo Save Map](Sitafei-De-Chuanshuo-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sitafei-de-chuanshuo/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`62` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `6` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `100` ROM pointer tables (`≥32` entries, `6` `≥200`) · `0` relative `u32` TOCs · `290` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x29dc78`, `0x29dc94`, `0x29dcb0`, `0x29dccc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
