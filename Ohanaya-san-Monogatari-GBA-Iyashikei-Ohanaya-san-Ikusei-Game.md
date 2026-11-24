# Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A87J-r0-d094ceae9e10710b.html)** · **[Save Format Map](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game-Save-map)**

- **Full Release Title:** Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game (Japan)
- **Game Code / Family:** `A87J` / `A87`
- **Release Key:** `A87J-r0-d094ceae9e10710b`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A87J-r0-d094ceae9e10710b-boot.png) ![Loaded](screenshots/A87J-r0-d094ceae9e10710b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game Save Map](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ohanaya-san-monogatari-gba-iyashikei-ohanaya-san-ikusei-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`20` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `364` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000cb0`, `0x001460`, `0x0014e4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001820`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0796d6`, `0x086ffc`, `0x12874c`, `0x6b2c04`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
