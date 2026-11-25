# Barnyard

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBYX-r0-6ff7310164563ca8.html)** · **[Save Format Map](Barnyard-Save-map)**

- **Full Release Title:** Barnyard (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BBYX` / `BBY`
- **Release Key:** `BBYX-r0-6ff7310164563ca8`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BBYX-r0-6ff7310164563ca8-boot.png) ![Loaded](screenshots/BBYX-r0-6ff7310164563ca8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Barnyard Save Map](Barnyard-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/barnyard/barnyard.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/barnyard/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`123` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `9` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `1` `≥200`) · `114` relative `u32` TOCs · `382` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cc95a`, `0x0ef536`, `0x0fee60`, `0x112cb8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
