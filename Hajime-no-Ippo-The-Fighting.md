# Hajime no Ippo - The Fighting!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2HJ-r0-5cbc2753a76523a7.html)** · **[Save Format Map](Hajime-no-Ippo-The-Fighting-Save-map)**

- **Full Release Title:** Hajime no Ippo - The Fighting! (Japan)
- **Game Code / Family:** `A2HJ` / `A2H`
- **Release Key:** `A2HJ-r0-5cbc2753a76523a7`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2HJ-r0-5cbc2753a76523a7-boot.png) ![Loaded](screenshots/A2HJ-r0-5cbc2753a76523a7-loaded.png) ![Live VRAM Tiles](screenshots/A2HJ-r0-5cbc2753a76523a7-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hajime no Ippo - The Fighting! Save Map](Hajime-no-Ippo-The-Fighting-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hajime-no-ippo-the-fighting/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1236` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/155` · PRAM ROM matches: `2/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `0` `≥200`) · `10` relative `u32` TOCs · `557` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0026f0`, `0x002880`, `0x0029bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002ab0`, `0x002b88`, `0x002c60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x59547c`, `0x619eea`, `0x68b544`, `0x69e4b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
