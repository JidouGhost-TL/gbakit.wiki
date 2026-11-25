# Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B53E-r0-424246a0522d14b4.html)** · **[Save Format Map](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage-Save-map)**

- **Full Release Title:** Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage (USA)
- **Game Code / Family:** `B53E` / `B53`
- **Release Key:** `B53E-r0-424246a0522d14b4`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B53E-r0-424246a0522d14b4-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage Save Map](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/crash-and-spyro-superpack-spyro-orange-the-cortex-conspiracy-crash-bandicoot-purple-riptos-rampage/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `617` · RLE (`0x30`): `4` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V126`, `EEPROM_V126`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`417` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `9` `≥200`) · `383` relative `u32` TOCs · `247` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `invalid code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0168b8`, `0x01692c`, `0x016a88` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x016f38`, `0x036010`, `0x036078`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x01447c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03b5fa`, `0x37ff8a`, `0x614ab6`, `0x94abc6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
