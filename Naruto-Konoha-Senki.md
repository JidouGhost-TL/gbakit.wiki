# Naruto - Konoha Senki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AUEJ-r0-c752e859f94492af.html)**

- **Full Release Title:** Naruto - Konoha Senki (Japan)
- **Game Code / Family:** `AUEJ` / `AUE`
- **Release Key:** `AUEJ-r0-c752e859f94492af`
- **Engine / SDK Community:** `comm-056`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AUEJ-r0-c752e859f94492af-boot.png) ![Live VRAM Tiles](screenshots/AUEJ-r0-c752e859f94492af-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `818` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V103`
- **Live mGBA VRAM/PRAM Probe (600f):** `840` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/102` · PRAM ROM matches: `1/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `3` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `51` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `86` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06208c`, `0x06210c`, `0x062138` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0624a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cfc4e`, `0x12b220`, `0x33eeae`, `0x34efd2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
