# Crazy Taxi - Catch a Ride

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3CE-r0-39996ec9c561f68e.html)**

- **Full Release Title:** Crazy Taxi - Catch a Ride (USA)
- **Game Code / Family:** `A3CE` / `A3C`
- **Release Key:** `A3CE-r0-39996ec9c561f68e`
- **Engine / SDK Community:** `comm-060`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A3CE-r0-39996ec9c561f68e-boot.png) ![Live VRAM Tiles](screenshots/A3CE-r0-39996ec9c561f68e-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1018` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/141` · PRAM ROM matches: `2/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`163` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `223` ROM pointer tables (`≥32` entries, `5` `≥200`) · `67` relative `u32` TOCs · `247` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2959ba`, `0x2995ee`, `0x29e1a6`, `0x2a8b46`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
