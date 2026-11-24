# Black Belt Challenge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AB6P-r0-7b0a5a6e0a2d7ced.html)** · **[Save Format Map](Black-Belt-Challenge-Save-map)**

- **Full Release Title:** Black Belt Challenge (Europe)
- **Game Code / Family:** `AB6P` / `AB6`
- **Release Key:** `AB6P-r0-7b0a5a6e0a2d7ced`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AB6P-r0-7b0a5a6e0a2d7ced-boot.png) ![Loaded](screenshots/AB6P-r0-7b0a5a6e0a2d7ced-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Black Belt Challenge Save Map](Black-Belt-Challenge-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/black-belt-challenge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`166` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `20` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `54` relative `u32` TOCs · `192` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05429c`, `0x089f1e`, `0x089f3c`, `0x1283d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
