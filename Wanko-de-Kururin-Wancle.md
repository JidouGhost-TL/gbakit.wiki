# Wanko de Kururin! Wancle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWKJ-r0-6291b1a21f840892.html)** · **[Save Format Map](Wanko-de-Kururin-Wancle-Save-map)**

- **Full Release Title:** Wanko de Kururin! Wancle (Japan)
- **Game Code / Family:** `BWKJ` / `BWK`
- **Release Key:** `BWKJ-r0-6291b1a21f840892`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BWKJ-r0-6291b1a21f840892-boot.png) ![Loaded](screenshots/BWKJ-r0-6291b1a21f840892-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wanko de Kururin! Wancle Save Map](Wanko-de-Kururin-Wancle-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wanko-de-kururin-wancle/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `5089` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `14` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `102` relative `u32` TOCs · `182` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0022ac`, `0x00232c`, `0x002358` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0026b8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3f4864`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ad4a8`, `0x175ab0`, `0x18de26`, `0x251c38`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
