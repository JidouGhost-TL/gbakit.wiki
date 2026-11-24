# Backyard Sports - Basketball 2007

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BB7E-r0-c373a662ff16d960.html)** · **[Save Format Map](Backyard-Sports-Basketball-2007-Save-map)**

- **Full Release Title:** Backyard Sports - Basketball 2007 (USA)
- **Game Code / Family:** `BB7E` / `BB7`
- **Release Key:** `BB7E-r0-c373a662ff16d960`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BB7E-r0-c373a662ff16d960-boot.png) ![Loaded](screenshots/BB7E-r0-c373a662ff16d960-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Backyard Sports - Basketball 2007 Save Map](Backyard-Sports-Basketball-2007-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/backyard-sports-basketball-2007/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`769` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `13` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `1` `≥200`) · `15` relative `u32` TOCs · `88` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x064d6c`, `0x064ea8`, `0x065268` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x065514`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x078b2e`, `0x0c249e`, `0x3a27f4`, `0x3a31bc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
