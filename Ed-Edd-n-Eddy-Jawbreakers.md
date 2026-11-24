# Ed, Edd n Eddy - Jawbreakers!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AE3E-r0-16e771542c2db172.html)** · **[Save Format Map](Ed-Edd-n-Eddy-Jawbreakers-Save-map)**

- **Full Release Title:** Ed, Edd n Eddy - Jawbreakers! (USA)
- **Game Code / Family:** `AE3E` / `AE3`
- **Release Key:** `AE3E-r0-16e771542c2db172`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AE3E-r0-16e771542c2db172-boot.png) ![Loaded](screenshots/AE3E-r0-16e771542c2db172-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ed, Edd n Eddy - Jawbreakers! Save Map](Ed-Edd-n-Eddy-Jawbreakers-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ed-edd-n-eddy-jawbreakers/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `6` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`570` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `444` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
