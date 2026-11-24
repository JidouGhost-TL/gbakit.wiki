# Iridion II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/1234-r0-c3e296ed6806f48f.html)**

- **Full Release Title:** Iridion II (USA) (Beta)
- **Game Code / Family:** `1234` / `123`
- **Release Key:** `1234-r0-c3e296ed6806f48f`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/1234-r0-c3e296ed6806f48f-boot.png) ![Live VRAM Tiles](screenshots/1234-r0-c3e296ed6806f48f-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `285` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1599` non-zero tiles · `28` active palettes · VRAM ROM matches: `0/171` · PRAM ROM matches: `1/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`63` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `10` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `3` relative `u32` TOCs · `1,229` OAM metasprite hits · FourCC archives: `GAX2`, `TEXT`, `LZ77`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2574cc`, `0x4cc99c`, `0x4d75fa`, `0x4d7a28` · ARM SWI 0x25 (`0xEF000025`): `0x22f6e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
