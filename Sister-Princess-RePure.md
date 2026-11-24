# Sister Princess - RePure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4PJ-r0-99489142a45d4287.html)** · **[Save Format Map](Sister-Princess-RePure-Save-map)**

- **Full Release Title:** Sister Princess - RePure (Japan)
- **Game Code / Family:** `A4PJ` / `A4P`
- **Release Key:** `A4PJ-r0-99489142a45d4287`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4PJ-r0-99489142a45d4287-boot.png) ![Loaded](screenshots/A4PJ-r0-99489142a45d4287-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sister Princess - RePure Save Map](Sister-Princess-RePure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sister-princess-repure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1458` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `23` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `160` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x053b9c`, `0x0668ae`, `0x07b274`, `0x07b518`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
