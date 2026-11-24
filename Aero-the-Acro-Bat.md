# Aero the Acro-Bat

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAOE-r0-2d1631c5568a5890.html)** · **[Save Format Map](Aero-the-Acro-Bat-Save-map)**

- **Full Release Title:** Aero the Acro-Bat (USA)
- **Game Code / Family:** `AAOE` / `AAO`
- **Release Key:** `AAOE-r0-2d1631c5568a5890`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAOE-r0-2d1631c5568a5890-boot.png) ![Loaded](screenshots/AAOE-r0-2d1631c5568a5890-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Aero the Acro-Bat Save Map](Aero-the-Acro-Bat-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/aero-the-acro-bat/aero-the-acro-bat.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aero-the-acro-bat/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `159` · RLE (`0x30`): `11` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`12` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `424` · Huffman `0x13`: `16` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `2` `≥200`) · `91` relative `u32` TOCs · `120` OAM metasprite hits · FourCC archives: `GBAMOD2.`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cfc28`, `0x0ec678`, `0x14b164`, `0x1c74e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
