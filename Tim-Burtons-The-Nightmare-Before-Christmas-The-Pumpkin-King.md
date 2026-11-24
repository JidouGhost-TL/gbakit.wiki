# Tim Burton's The Nightmare Before Christmas - The Pumpkin King

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BNCE-r0-01417b3bd73133a9.html)** · **[Save Format Map](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King-Save-map)**

- **Full Release Title:** Tim Burton's The Nightmare Before Christmas - The Pumpkin King (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BNCE` / `BNC`
- **Release Key:** `BNCE-r0-01417b3bd73133a9`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BNCE-r0-01417b3bd73133a9-boot.png) ![Loaded](screenshots/BNCE-r0-01417b3bd73133a9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tim Burton's The Nightmare Before Christmas - The Pumpkin King Save Map](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tim-burtons-the-nightmare-before-christmas-the-pumpkin-king/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`355` ASCII strings · `21` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `12` `≥200`) · `3` relative `u32` TOCs · `264` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0005cc`, `0x000614`, `0x0009bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ad4`, `0x000c00`, `0x000d1c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01779c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0178a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x103cd6`, `0x27836e`, `0x278580`, `0x29b89e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
