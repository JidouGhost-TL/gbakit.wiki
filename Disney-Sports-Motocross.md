# Disney Sports - Motocross

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOME-r0-97a54acad2b7cec3.html)** · **[Save Format Map](Disney-Sports-Motocross-Save-map)**

- **Full Release Title:** Disney Sports - Motocross (USA)
- **Game Code / Family:** `AOME` / `AOM`
- **Release Key:** `AOME-r0-97a54acad2b7cec3`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AOME-r0-97a54acad2b7cec3-boot.png) ![Loaded](screenshots/AOME-r0-97a54acad2b7cec3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Disney Sports - Motocross Save Map](Disney-Sports-Motocross-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/disney-sports-motocross/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `17` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`14` ASCII strings · `156` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `5` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `1` `≥200`) · `131` relative `u32` TOCs · `272` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x018e80`, `0x018eb0`, `0x019638` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0194f4`, `0x019e48`, `0x01a048`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x182c20`, `0x19888e`, `0x1aad22`, `0x21b9c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
