# Hachiemon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8EJ-r0-9462d7cfcd807b43.html)** · **[Save Format Map](Hachiemon-Save-map)**

- **Full Release Title:** Hachiemon (Japan)
- **Game Code / Family:** `A8EJ` / `A8E`
- **Release Key:** `A8EJ-r0-9462d7cfcd807b43`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A8EJ-r0-9462d7cfcd807b43-boot.png) ![Loaded](screenshots/A8EJ-r0-9462d7cfcd807b43-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hachiemon Save Map](Hachiemon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hachiemon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1086` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `4` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `71` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `154` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x088e70`, `0x19cb2c`, `0x207530`, `0x23ccd2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
