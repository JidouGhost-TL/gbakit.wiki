# Yu-Gi-Oh! - Reshef of Destruction

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY8E-r0-b64014de39862621.html)** · **[Save Format Map](Yu-Gi-Oh-Reshef-of-Destruction-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! - Reshef of Destruction (USA)
- **Game Code / Family:** `AY8E` / `AY8`
- **Release Key:** `AY8E-r0-b64014de39862621`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AY8E-r0-b64014de39862621-boot.png) ![Loaded](screenshots/AY8E-r0-b64014de39862621-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! - Reshef of Destruction Save Map](Yu-Gi-Oh-Reshef-of-Destruction-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-reshef-of-destruction/yu-gi-oh-reshef-of-destruction.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-reshef-of-destruction/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `848` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`30,948` ASCII strings · `194` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `82` ROM pointer tables (`≥32` entries, `16` `≥200`) · `31` relative `u32` TOCs · `331` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter a password`, `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x030c50`, `0x030cd8`, `0x032748` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030c58`, `0x030cfc`, `0x032844`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x075ab2`, `0x085132`, `0x0e3594`, `0x2dec02`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
