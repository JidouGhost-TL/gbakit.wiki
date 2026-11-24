# Sheep

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEPP-r0-d76908c941ec3495.html)** · **[Save Format Map](Sheep-Save-map)**

- **Full Release Title:** Sheep (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AEPP` / `AEP`
- **Release Key:** `AEPP-r0-d76908c941ec3495`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AEPP-r0-d76908c941ec3495-boot.png) ![Loaded](screenshots/AEPP-r0-d76908c941ec3495-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sheep Save Map](Sheep-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sheep/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `16` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`849` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `4` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `10` `≥200`) · `10` relative `u32` TOCs · `120` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b03bc`, `0x0f65a0`, `0x0fa108`, `0x141330`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
