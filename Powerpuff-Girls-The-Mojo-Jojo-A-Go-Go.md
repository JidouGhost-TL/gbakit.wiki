# Powerpuff Girls, The - Mojo Jojo A-Go-Go

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APTP-r0-1a4e89c2c79f774e.html)** · **[Save Format Map](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go-Save-map)**

- **Full Release Title:** Powerpuff Girls, The - Mojo Jojo A-Go-Go (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `APTP` / `APT`
- **Release Key:** `APTP-r0-1a4e89c2c79f774e`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APTP-r0-1a4e89c2c79f774e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Powerpuff Girls, The - Mojo Jojo A-Go-Go Save Map](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/powerpuff-girls-the-mojo-jojo-a-go-go/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`124` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `5` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `11` `≥200`) · `21` relative `u32` TOCs · `405` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04d830`, `0x04d890`, `0x04daa8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x3fe294`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d75e4`, `0x0f9272`, `0x0fe116`, `0x16cc4c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
