# TOCA World Touring Cars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATQP-r0-6d5782b97029e083.html)** · **[Save Format Map](TOCA-World-Touring-Cars-Save-map)**

- **Full Release Title:** TOCA World Touring Cars (Europe)
- **Game Code / Family:** `ATQP` / `ATQ`
- **Release Key:** `ATQP-r0-6d5782b97029e083`
- **Engine / SDK Community:** `comm-070`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ATQP-r0-6d5782b97029e083-boot.png) ![Loaded](screenshots/ATQP-r0-6d5782b97029e083-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[TOCA World Touring Cars Save Map](TOCA-World-Touring-Cars-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/toca-world-touring-cars/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `314` · RLE (`0x30`): `0` · Compressed Pointer Tables: `126` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`160` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `3` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `0` `≥200`) · `5` relative `u32` TOCs · `255` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x025d54`, `0x026280`, `0x0262b4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x026768`, `0x0267f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
