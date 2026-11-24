# Frogger - Mahou no Kuni no Daibouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFBJ-r0-3ce3cf6c51e1af54.html)** · **[Save Format Map](Frogger-Mahou-no-Kuni-no-Daibouken-Save-map)**

- **Full Release Title:** Frogger - Mahou no Kuni no Daibouken (Japan)
- **Game Code / Family:** `AFBJ` / `AFB`
- **Release Key:** `AFBJ-r0-3ce3cf6c51e1af54`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AFBJ-r0-3ce3cf6c51e1af54-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Frogger - Mahou no Kuni no Daibouken Save Map](Frogger-Mahou-no-Kuni-no-Daibouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/frogger-mahou-no-kuni-no-daibouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,305` ASCII strings · `17` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `4` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `122` ROM pointer tables (`≥32` entries, `5` `≥200`) · `10` relative `u32` TOCs · `425` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005eac`, `0x006028`, `0x00605c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00656c`, `0x006a84`, `0x006c50`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x6a93b4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x6a9c0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03e906`, `0x1171e6`, `0x18e0a8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
