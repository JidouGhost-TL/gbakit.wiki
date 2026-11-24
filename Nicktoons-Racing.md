# Nicktoons Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANQE-r0-7dc93a355519b8bf.html)** · **[Save Format Map](Nicktoons-Racing-Save-map)**

- **Full Release Title:** Nicktoons Racing (USA)
- **Game Code / Family:** `ANQE` / `ANQ`
- **Release Key:** `ANQE-r0-7dc93a355519b8bf`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ANQE-r0-7dc93a355519b8bf-boot.png) ![Loaded](screenshots/ANQE-r0-7dc93a355519b8bf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nicktoons Racing Save Map](Nicktoons-Racing-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nicktoons-racing/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`41` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `37` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `15` relative `u32` TOCs · `218` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x017764`, `0x01788c`, `0x017900` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017bd8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5f70`, `0x2946c8`, `0x2a71e2`, `0x392002`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
