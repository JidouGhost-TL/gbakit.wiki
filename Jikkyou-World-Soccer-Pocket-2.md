# Jikkyou World Soccer Pocket 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJKJ-r0-5cfd354c5dcba758.html)** · **[Save Format Map](Jikkyou-World-Soccer-Pocket-2-Save-map)**

- **Full Release Title:** Jikkyou World Soccer Pocket 2 (Japan)
- **Game Code / Family:** `AJKJ` / `AJK`
- **Release Key:** `AJKJ-r0-5cfd354c5dcba758`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AJKJ-r0-5cfd354c5dcba758-boot.png) ![Loaded](screenshots/AJKJ-r0-5cfd354c5dcba758-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jikkyou World Soccer Pocket 2 Save Map](Jikkyou-World-Soccer-Pocket-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/jikkyou-world-soccer-pocket-2/jikkyou-world-soccer-pocket-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jikkyou-world-soccer-pocket-2/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `35` · RLE (`0x30`): `147` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `4` `≥200`) · `10` relative `u32` TOCs · `204` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000348`, `0x084864`, `0x0848a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x086914`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3fed06`, `0x58b746`, `0x5dcebe`, `0x60ab06`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
