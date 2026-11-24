# Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FGGJ-r0-6bde6ca5d03ef185.html)** · **[Save Format Map](Famicom-Mini-20-Ganbare-Goemon-Karakuri-Douchuu-Save-map)**

- **Full Release Title:** Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu (Japan)
- **Game Code / Family:** `FGGJ` / `FGG`
- **Release Key:** `FGGJ-r0-6bde6ca5d03ef185`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FGGJ-r0-6bde6ca5d03ef185-boot.png) ![Loaded](screenshots/FGGJ-r0-6bde6ca5d03ef185-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu Save Map](Famicom-Mini-20-Ganbare-Goemon-Karakuri-Douchuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-20-ganbare-goemon-karakuri-douchuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `2` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `354` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05fd1a`, `0x0602e8`, `0x0a4558`, `0x0fcd30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
