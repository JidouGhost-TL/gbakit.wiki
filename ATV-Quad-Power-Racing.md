# ATV - Quad Power Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQRE-r0-38a4591cb8d1234e.html)**

- **Full Release Title:** ATV - Quad Power Racing (USA, Europe)
- **Game Code / Family:** `AQRE` / `AQR`
- **Release Key:** `AQRE-r0-38a4591cb8d1234e`
- **Engine / SDK Community:** `comm-023`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AQRE-r0-38a4591cb8d1234e-boot.png) ![Live VRAM Tiles](screenshots/AQRE-r0-38a4591cb8d1234e-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1318` non-zero tiles · `18` active palettes · VRAM ROM matches: `153/155` · PRAM ROM matches: `1/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `6` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `18` relative `u32` TOCs · `134` OAM metasprite hits · FourCC archives: `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0761e0`, `0x101246`, `0x102a72`, `0x176694`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
