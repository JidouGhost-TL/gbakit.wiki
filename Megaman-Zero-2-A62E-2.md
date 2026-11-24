# Megaman Zero 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A62E-r0-43ab6753ac99d00b.html)** · **[Save Format Map](Megaman-Zero-2-A62E-2-Save-map)**

- **Full Release Title:** Megaman Zero 2 (USA)
- **Game Code / Family:** `A62E` / `A62`
- **Release Key:** `A62E-r0-43ab6753ac99d00b`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A62E-r0-43ab6753ac99d00b-boot.png) ![Live VRAM Tiles](screenshots/A62E-r0-43ab6753ac99d00b-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman Zero 2 Save Map](Megaman-Zero-2-A62E-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-2-a62e-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`77` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `7` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `79` ROM pointer tables (`≥32` entries, `7` `≥200`) · `9` relative `u32` TOCs · `335` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
