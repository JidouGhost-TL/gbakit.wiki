# Hardcore Pinball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH6E-r0-6a0c96543627c880.html)** · **[Save Format Map](Hardcore-Pinball-Save-map)**

- **Full Release Title:** Hardcore Pinball (USA, Europe)
- **Game Code / Family:** `AH6E` / `AH6`
- **Release Key:** `AH6E-r0-6a0c96543627c880`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AH6E-r0-6a0c96543627c880-boot.png) ![Loaded](screenshots/AH6E-r0-6a0c96543627c880-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hardcore Pinball Save Map](Hardcore-Pinball-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hardcore-pinball/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`34` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `19` relative `u32` TOCs · `149` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
