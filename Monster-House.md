# Monster House

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQ7P-r0-8110f704ea9727f4.html)** · **[Save Format Map](Monster-House-Save-map)**

- **Full Release Title:** Monster House (Europe)
- **Game Code / Family:** `BQ7P` / `BQ7`
- **Release Key:** `BQ7P-r0-8110f704ea9727f4`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQ7P-r0-8110f704ea9727f4-boot.png) ![Loaded](screenshots/BQ7P-r0-8110f704ea9727f4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster House Save Map](Monster-House-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-house/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`75` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `67` ROM pointer tables (`≥32` entries, `1` `≥200`) · `138` relative `u32` TOCs · `255` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03304c`, `0x03317c`, `0x037834` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x037950`, `0x0379b4`, `0x037a20`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x032614`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7f832c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0325dc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x7f8334`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7f8338`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x7f8328`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04990e`, `0x49cc34`, `0x49cdf4`, `0x49d4f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
