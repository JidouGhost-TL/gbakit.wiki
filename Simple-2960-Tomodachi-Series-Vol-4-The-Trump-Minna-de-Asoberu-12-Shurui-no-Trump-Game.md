# Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BS4J-r1-bf8d828a0a2a70f4.html)** · **[Save Format Map](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game-Save-map)**

- **Full Release Title:** Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game (Japan) (Rev 1)
- **Game Code / Family:** `BS4J` / `BS4`
- **Release Key:** `BS4J-r1-bf8d828a0a2a70f4`
- **Engine / SDK Community:** `comm-027`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BS4J-r1-bf8d828a0a2a70f4-boot.png) ![Loaded](screenshots/BS4J-r1-bf8d828a0a2a70f4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game Save Map](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/simple-2960-tomodachi-series-vol-4-the-trump-minna-de-asoberu-12-shurui-no-trump-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `4` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `3,413` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003a5c`, `0x00dd58`, `0x00ddb0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00de34`, `0x00de6c`, `0x00ded0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
