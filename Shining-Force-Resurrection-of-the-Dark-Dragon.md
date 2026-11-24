# Shining Force - Resurrection of the Dark Dragon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AF5E-r0-33bcb4f2b3591187.html)** · **[Save Format Map](Shining-Force-Resurrection-of-the-Dark-Dragon-Save-map)**

- **Full Release Title:** Shining Force - Resurrection of the Dark Dragon (USA)
- **Game Code / Family:** `AF5E` / `AF5`
- **Release Key:** `AF5E-r0-33bcb4f2b3591187`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AF5E-r0-33bcb4f2b3591187-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shining Force - Resurrection of the Dark Dragon Save Map](Shining-Force-Resurrection-of-the-Dark-Dragon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shining-force-resurrection-of-the-dark-dragon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) · custom 1-byte charmap (base 'A' = 0x48) (`11` ASCII strings · `42` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `7` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `79` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `149` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0893dc`, `0x0fac00`, `0x1022b8`, `0x10e1c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
