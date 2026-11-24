# Mortal Kombat - Deadly Alliance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXDP-r0-8822be14a830ca26.html)** · **[Save Format Map](Mortal-Kombat-Deadly-Alliance-Save-map)**

- **Full Release Title:** Mortal Kombat - Deadly Alliance (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AXDP` / `AXD`
- **Release Key:** `AXDP-r0-8822be14a830ca26`
- **Engine / SDK Community:** `comm-084`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AXDP-r0-8822be14a830ca26-boot.png) ![Loaded](screenshots/AXDP-r0-8822be14a830ca26-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mortal Kombat - Deadly Alliance Save Map](Mortal-Kombat-Deadly-Alliance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mortal-kombat-deadly-alliance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `7` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `103` ROM pointer tables (`≥32` entries, `2` `≥200`) · `26` relative `u32` TOCs · `192` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x043cf0`, `0x043d88`, `0x043dd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x043d7c`, `0x043f40`, `0x043f9c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x3854a8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1552ca`, `0x27f3ea`, `0x30bd8c`, `0x44fdb4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
