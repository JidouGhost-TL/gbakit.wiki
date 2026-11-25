# Hamster Paradise - Pure Heart

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A82J-r0-778cd7ab8e06c05c.html)** · **[Save Format Map](Hamster-Paradise-Pure-Heart-Save-map)**

- **Full Release Title:** Hamster Paradise - Pure Heart (Japan)
- **Game Code / Family:** `A82J` / `A82`
- **Release Key:** `A82J-r0-778cd7ab8e06c05c`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A82J-r0-778cd7ab8e06c05c-boot.png) ![Loaded](screenshots/A82J-r0-778cd7ab8e06c05c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamster Paradise - Pure Heart Save Map](Hamster-Paradise-Pure-Heart-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamster-paradise-pure-heart/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `6811` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `31` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `1` `≥200`) · `62` relative `u32` TOCs · `198` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00b2a4`, `0x00b324`, `0x00b350` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b6b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04df70`, `0x21534e`, `0x2b8a7c`, `0x326328`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
