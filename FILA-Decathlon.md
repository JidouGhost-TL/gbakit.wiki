# FILA Decathlon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFLP-r0-437cc4baa0819db4.html)** · **[Save Format Map](FILA-Decathlon-Save-map)**

- **Full Release Title:** FILA Decathlon (Europe) (En,Fr,De,Es,It,Sv)
- **Game Code / Family:** `AFLP` / `AFL`
- **Release Key:** `AFLP-r0-437cc4baa0819db4`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AFLP-r0-437cc4baa0819db4-boot.png) ![Loaded](screenshots/AFLP-r0-437cc4baa0819db4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[FILA Decathlon Save Map](FILA-Decathlon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fila-decathlon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `934` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`90` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `3` `≥200`) · `30` relative `u32` TOCs · `153` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00ae98`, `0x012468`, `0x012528` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x013630`, `0x01b520`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
