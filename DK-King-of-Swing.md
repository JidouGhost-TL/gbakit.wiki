# DK - King of Swing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBKP-r0-e19a05e73a548d7c.html)** · **[Save Format Map](DK-King-of-Swing-Save-map)**

- **Full Release Title:** DK - King of Swing (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BBKP` / `BBK`
- **Release Key:** `BBKP-r0-e19a05e73a548d7c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BBKP-r0-e19a05e73a548d7c-boot.png) ![Loaded](screenshots/BBKP-r0-e19a05e73a548d7c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[DK - King of Swing Save Map](DK-King-of-Swing-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/dk-king-of-swing/dk-king-of-swing.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dk-king-of-swing/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `11` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`319` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `11` `≥200`) · `31` relative `u32` TOCs · `427` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter a password`, `password`, `wrong password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x71eedc`, `0x8866fc`, `0x8867ac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x885114`, `0x8867b0`, `0x8868cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x9fe7f6`, `0xa1eacc`, `0xa4f116`, `0xa7fb10`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
