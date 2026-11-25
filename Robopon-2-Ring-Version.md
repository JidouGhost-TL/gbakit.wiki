# Robopon 2 - Ring Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARPE-r0-3311053265f29a9b.html)** · **[Save Format Map](Robopon-2-Ring-Version-Save-map)**

- **Full Release Title:** Robopon 2 - Ring Version (USA)
- **Game Code / Family:** `ARPE` / `ARP`
- **Release Key:** `ARPE-r0-3311053265f29a9b`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ARPE-r0-3311053265f29a9b-boot.png) ![Loaded](screenshots/ARPE-r0-3311053265f29a9b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Robopon 2 - Ring Version Save Map](Robopon-2-Ring-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robopon-2-ring-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3050` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`424` ASCII strings · `2` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `35` · LZ77 `0x11/12`: `36` · Huffman `0x13`: `14` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03df80`, `0x03e018`, `0x03e1a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x048410`, `0x048474`, `0x0484e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x049322`, `0x0ab092`, `0x0ecca6`, `0x12aeda`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
