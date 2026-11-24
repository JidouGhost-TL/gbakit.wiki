# Gauntlet - Dark Legacy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYGE-r0-0e047503cb6cbf83.html)** · **[Save Format Map](Gauntlet-Dark-Legacy-Save-map)**

- **Full Release Title:** Gauntlet - Dark Legacy (USA)
- **Game Code / Family:** `AYGE` / `AYG`
- **Release Key:** `AYGE-r0-0e047503cb6cbf83`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AYGE-r0-0e047503cb6cbf83-boot.png) ![Loaded](screenshots/AYGE-r0-0e047503cb6cbf83-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gauntlet - Dark Legacy Save Map](Gauntlet-Dark-Legacy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gauntlet-dark-legacy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `2` `≥200`) · `86` relative `u32` TOCs · `194` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000f1c`, `0x000f6c`, `0x014b18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f20`, `0x014d40`, `0x014ea4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4b6940`, `0x515c9c`, `0x66d920`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
