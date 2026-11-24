# Madden NFL 2003

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANJE-r0-91e64ae7a24c2315.html)** · **[Save Format Map](Madden-NFL-2003-Save-map)**

- **Full Release Title:** Madden NFL 2003 (USA)
- **Game Code / Family:** `ANJE` / `ANJ`
- **Release Key:** `ANJE-r0-91e64ae7a24c2315`
- **Engine / SDK Community:** `comm-032`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ANJE-r0-91e64ae7a24c2315-boot.png) ![Loaded](screenshots/ANJE-r0-91e64ae7a24c2315-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Madden NFL 2003 Save Map](Madden-NFL-2003-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/madden-nfl-2003/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `13` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `124` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006a18`, `0x006a44`, `0x006c98` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0002d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01b6f6`, `0x167e7c`, `0x2d4fc8`, `0x38c440`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
