# Salt Lake 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AS5E-r0-f78471e44924237a.html)**

- **Full Release Title:** Salt Lake 2002 (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AS5E` / `AS5`
- **Release Key:** `AS5E-r0-f78471e44924237a`
- **Engine / SDK Community:** `comm-083`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AS5E-r0-f78471e44924237a-boot.png) ![Live VRAM Tiles](screenshots/AS5E-r0-f78471e44924237a-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `52` · RLE (`0x30`): `391` · Compressed Pointer Tables: `17` · SDK Save Tags: `EEPROM_V121`
- **Live mGBA VRAM/PRAM Probe (600f):** `542` non-zero tiles · `1` active palettes · VRAM ROM matches: `60/67` · PRAM ROM matches: `0/0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`114` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `20` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `24` relative `u32` TOCs · `747` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26ba14`, `0x2750e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
