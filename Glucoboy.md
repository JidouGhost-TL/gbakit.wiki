# Glucoboy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJGE-r0-7b7a8085b4af16dc.html)** · **[Save Format Map](Glucoboy-Save-map)**

- **Full Release Title:** Glucoboy (Australia)
- **Game Code / Family:** `BJGE` / `BJG`
- **Release Key:** `BJGE-r0-7b7a8085b4af16dc`
- **Engine / SDK Community:** `comm-028`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BJGE-r0-7b7a8085b4af16dc-boot.png) ![Loaded](screenshots/BJGE-r0-7b7a8085b4af16dc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Glucoboy Save Map](Glucoboy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/glucoboy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `16300` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `9` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `4` `≥200`) · `212` relative `u32` TOCs · `381` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f79fc`, `0x25514c`, `0x26dd62`, `0x26dfc8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
