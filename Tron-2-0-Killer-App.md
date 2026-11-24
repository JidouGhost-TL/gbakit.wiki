# Tron 2.0 - Killer App

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTNP-r0-486e444fbb8a030d.html)** · **[Save Format Map](Tron-2-0-Killer-App-Save-map)**

- **Full Release Title:** Tron 2.0 - Killer App (Europe)
- **Game Code / Family:** `BTNP` / `BTN`
- **Release Key:** `BTNP-r0-486e444fbb8a030d`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTNP-r0-486e444fbb8a030d-boot.png) ![Loaded](screenshots/BTNP-r0-486e444fbb8a030d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tron 2.0 - Killer App Save Map](Tron-2-0-Killer-App-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tron-2-0-killer-app/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`11` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `2` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `0` `≥200`) · `4` relative `u32` TOCs · `266` OAM metasprite hits · FourCC archives: `MThd`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0151e0`, `0x0152dc`, `0x0153d4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015dcc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x136b14`, `0x1bbcb4`, `0x1bfbc8`, `0x1f2cea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
