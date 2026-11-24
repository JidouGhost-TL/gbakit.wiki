# Kid Paddle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BD6E-r0-61faf7b6a44782d6.html)** · **[Save Format Map](Kid-Paddle-BD6E-Save-map)**

- **Full Release Title:** Kid Paddle (Europe) (Fr,Nl) (Beta 1) (2005-06-28)
- **Game Code / Family:** `BD6E` / `BD6`
- **Release Key:** `BD6E-r0-61faf7b6a44782d6`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BD6E-r0-61faf7b6a44782d6-boot.png) ![Loaded](screenshots/BD6E-r0-61faf7b6a44782d6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kid Paddle Save Map](Kid-Paddle-BD6E-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kid-paddle-bd6e/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,425` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `5` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `1` `≥200`) · `73` relative `u32` TOCs · `268` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x21c6c4`, `0x21c800`, `0x21cbc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x21ce6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x363204`, `0x364b04`, `0x365400`, `0x3677bc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
