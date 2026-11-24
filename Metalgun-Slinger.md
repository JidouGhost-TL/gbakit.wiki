# Metalgun Slinger

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAPJ-r0-13119409b11008bd.html)** · **[Save Format Map](Metalgun-Slinger-Save-map)**

- **Full Release Title:** Metalgun Slinger (Japan)
- **Game Code / Family:** `AAPJ` / `AAP`
- **Release Key:** `AAPJ-r0-13119409b11008bd`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAPJ-r0-13119409b11008bd-boot.png) ![Loaded](screenshots/AAPJ-r0-13119409b11008bd-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metalgun Slinger Save Map](Metalgun-Slinger-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metalgun-slinger/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `563` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`, `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`7` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `112` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x585a42`, `0x5a25c4`, `0x631c70`, `0x635d1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
