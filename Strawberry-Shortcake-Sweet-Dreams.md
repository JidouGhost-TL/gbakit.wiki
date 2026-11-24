# Strawberry Shortcake - Sweet Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4TE-r0-b41e30193a241a20.html)**

- **Full Release Title:** Strawberry Shortcake - Sweet Dreams (USA)
- **Game Code / Family:** `B4TE` / `B4T`
- **Release Key:** `B4TE-r0-b41e30193a241a20`
- **Engine / SDK Community:** `comm-031`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B4TE-r0-b41e30193a241a20-boot.png) ![Live VRAM Tiles](screenshots/B4TE-r0-b41e30193a241a20-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `306` · RLE (`0x30`): `546` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `1238` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/155` · PRAM ROM matches: `2/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`154` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `7` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `158` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x124f0e`, `0x126cb2`, `0x16748e`, `0x188af0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
