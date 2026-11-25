# Harry Potter and the Order of the Phoenix

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJXE-r0-34391a3e3c7e2956.html)** · **[Save Format Map](Harry-Potter-and-the-Order-of-the-Phoenix-Save-map)**

- **Full Release Title:** Harry Potter and the Order of the Phoenix (USA, Europe) (En,Fr,De,Es,It,Nl,Da)
- **Game Code / Family:** `BJXE` / `BJX`
- **Release Key:** `BJXE-r0-34391a3e3c7e2956`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BJXE-r0-34391a3e3c7e2956-boot.png) ![Loaded](screenshots/BJXE-r0-34391a3e3c7e2956-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harry Potter and the Order of the Phoenix Save Map](Harry-Potter-and-the-Order-of-the-Phoenix-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harry-potter-and-the-order-of-the-phoenix/harry-potter-and-the-order-of-the-phoenix.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harry-potter-and-the-order-of-the-phoenix/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`9,018` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `92` ROM pointer tables (`≥32` entries, `27` `≥200`) · `150` relative `u32` TOCs · `220` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0xec21fc`
- **Password UI Strings:** `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05f524`, `0x354900`, `0x358634`, `0x3586e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
