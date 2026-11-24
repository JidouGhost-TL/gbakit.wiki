# AirForce Delta Storm

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAKE-r0-eaa3e8311569f86a.html)**

- **Full Release Title:** AirForce Delta Storm (USA) (En,Ja,Fr,De)
- **Game Code / Family:** `AAKE` / `AAK`
- **Release Key:** `AAKE-r0-eaa3e8311569f86a`
- **Engine / SDK Community:** `comm-066`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAKE-r0-eaa3e8311569f86a-boot.png) ![Live VRAM Tiles](screenshots/AAKE-r0-eaa3e8311569f86a-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `375` non-zero tiles · `5` active palettes · VRAM ROM matches: `0/48` · PRAM ROM matches: `0/1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `3` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `0` `≥200`) · `6` relative `u32` TOCs · `285` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x077dfa`, `0x0e08d2`, `0x1ca2aa`, `0x2dc41e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
