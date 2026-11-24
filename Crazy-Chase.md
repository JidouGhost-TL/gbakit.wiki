# Crazy Chase

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACCE-r0-663c9549c4de6c16.html)**

- **Full Release Title:** Crazy Chase (USA)
- **Game Code / Family:** `ACCE` / `ACC`
- **Release Key:** `ACCE-r0-663c9549c4de6c16`
- **Engine / SDK Community:** `comm-035`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACCE-r0-663c9549c4de6c16-boot.png) ![Live VRAM Tiles](screenshots/ACCE-r0-663c9549c4de6c16-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `102` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `878` non-zero tiles · `32` active palettes · VRAM ROM matches: `0/112` · PRAM ROM matches: `4/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`21` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `37` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `556` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0decb2`, `0x2dd4c0`, `0x319bfa`, `0x32561c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
