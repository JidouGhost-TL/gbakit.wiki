# Street Fighter Alpha 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZUP-r0-5696d5cf33c73b5d.html)** · **[Save Format Map](Street-Fighter-Alpha-3-AZUP-Save-map)**

- **Full Release Title:** Street Fighter Alpha 3 (Europe)
- **Game Code / Family:** `AZUP` / `AZU`
- **Release Key:** `AZUP-r0-5696d5cf33c73b5d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AZUP-r0-5696d5cf33c73b5d-boot.png) ![Loaded](screenshots/AZUP-r0-5696d5cf33c73b5d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Street Fighter Alpha 3 Save Map](Street-Fighter-Alpha-3-AZUP-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/street-fighter-alpha-3-azup/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `6` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `88` ROM pointer tables (`≥32` entries, `2` `≥200`) · `6` relative `u32` TOCs · `82` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d7d10`, `0x0d7e34`, `0x0d7f1c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d8200`, `0x1433ec`, `0x15b800`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x142d3c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1503d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x194470`, `0x1bb830`, `0x1d3696`, `0x1d9764`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
