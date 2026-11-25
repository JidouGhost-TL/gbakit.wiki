# Totally Spies!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTUE-r0-86e3b9d899afad71.html)** · **[Save Format Map](Totally-Spies-Save-map)**

- **Full Release Title:** Totally Spies! (USA)
- **Game Code / Family:** `BTUE` / `BTU`
- **Release Key:** `BTUE-r0-86e3b9d899afad71`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTUE-r0-86e3b9d899afad71-boot.png) ![Loaded](screenshots/BTUE-r0-86e3b9d899afad71-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Totally Spies! Save Map](Totally-Spies-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/totally-spies/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,640` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `82` relative `u32` TOCs · `115` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `wrong password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x261c14`, `0x261d50`, `0x262110` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x2623bc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2694a8`, `0x2694ea`, `0x2695e2`, `0x26a5e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
