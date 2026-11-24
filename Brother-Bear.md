# Brother Bear

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBRE-r0-aebaac20a98b6ba8.html)** · **[Save Format Map](Brother-Bear-Save-map)**

- **Full Release Title:** Brother Bear (USA)
- **Game Code / Family:** `BBRE` / `BBR`
- **Release Key:** `BBRE-r0-aebaac20a98b6ba8`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BBRE-r0-aebaac20a98b6ba8-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Brother Bear Save Map](Brother-Bear-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/brother-bear/brother-bear.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/brother-bear/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `14` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `133` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`43` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `3` `≥200`) · `197` relative `u32` TOCs · `267` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x0279d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3f288a`, `0x44cb14`, `0x46de66`, `0x47426e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
