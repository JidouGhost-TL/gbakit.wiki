# Dogz - Fashion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFEP-r0-bb5f803c69ec7f31.html)** · **[Save Format Map](Dogz-Fashion-Save-map)**

- **Full Release Title:** Dogz - Fashion (Europe)
- **Game Code / Family:** `BFEP` / `BFE`
- **Release Key:** `BFEP-r0-bb5f803c69ec7f31`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BFEP-r0-bb5f803c69ec7f31-boot.png) ![Loaded](screenshots/BFEP-r0-bb5f803c69ec7f31-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dogz - Fashion Save Map](Dogz-Fashion-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dogz-fashion/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`471` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `9` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `104` relative `u32` TOCs · `111` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e298`, `0x00e318`, `0x00e344` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00e6a4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1a1ca0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x073068`, `0x116840`, `0x16146e`, `0x1da3ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
