# Zapper - One Wicked Cricket!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZPE-r0-3b8b576d236b83cd.html)** · **[Save Format Map](Zapper-One-Wicked-Cricket-Save-map)**

- **Full Release Title:** Zapper - One Wicked Cricket! (USA)
- **Game Code / Family:** `AZPE` / `AZP`
- **Release Key:** `AZPE-r0-3b8b576d236b83cd`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AZPE-r0-3b8b576d236b83cd-boot.png) ![Loaded](screenshots/AZPE-r0-3b8b576d236b83cd-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zapper - One Wicked Cricket! Save Map](Zapper-One-Wicked-Cricket-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zapper-one-wicked-cricket/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `209` · RLE (`0x30`): `7` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `62` · Huffman `0x13`: `13` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `87` relative `u32` TOCs · `206` OAM metasprite hits · FourCC archives: `GBAMOD2.`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0001d0`, `0x00022c`, `0x0005f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0002e8`, `0x000350`, `0x0003c0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06a2c2`, `0x090216`, `0x0e4092`, `0x11e8c2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
