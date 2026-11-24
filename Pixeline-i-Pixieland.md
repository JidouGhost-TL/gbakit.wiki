# Pixeline i Pixieland

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQ9Q-r0-24d55fbb19b93ed8.html)** · **[Save Format Map](Pixeline-i-Pixieland-Save-map)**

- **Full Release Title:** Pixeline i Pixieland (Denmark)
- **Game Code / Family:** `BQ9Q` / `BQ9`
- **Release Key:** `BQ9Q-r0-24d55fbb19b93ed8`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQ9Q-r0-24d55fbb19b93ed8-boot.png) ![Loaded](screenshots/BQ9Q-r0-24d55fbb19b93ed8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pixeline i Pixieland Save Map](Pixeline-i-Pixieland-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pixeline-i-pixieland/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `563` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
