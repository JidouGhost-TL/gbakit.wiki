# Super Robot Taisen - Original Generation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOGE-r0-01a80584a608bd8d.html)** · **[Save Format Map](Super-Robot-Taisen-Original-Generation-Save-map)**

- **Full Release Title:** Super Robot Taisen - Original Generation (USA)
- **Game Code / Family:** `AOGE` / `AOG`
- **Release Key:** `AOGE-r0-01a80584a608bd8d`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AOGE-r0-01a80584a608bd8d-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Robot Taisen - Original Generation Save Map](Super-Robot-Taisen-Original-Generation-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-robot-taisen-original-generation/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`27` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `23` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `325` ROM pointer tables (`≥32` entries, `23` `≥200`) · `2` relative `u32` TOCs · `265` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
