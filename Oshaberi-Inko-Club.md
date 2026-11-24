# Oshaberi Inko Club

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AICJ-r0-284e982f5b7aa3dd.html)**

- **Full Release Title:** Oshaberi Inko Club (Japan) (Beta)
- **Game Code / Family:** `AICJ` / `AIC`
- **Release Key:** `AICJ-r0-284e982f5b7aa3dd`
- **Engine / SDK Community:** `comm-038`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AICJ-r0-284e982f5b7aa3dd-boot.png) ![Live VRAM Tiles](screenshots/AICJ-r0-284e982f5b7aa3dd-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`
- **Live mGBA VRAM/PRAM Probe (600f):** `263` non-zero tiles · `3` active palettes · VRAM ROM matches: `33/33` · PRAM ROM matches: `1/1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`4` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `8` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `3` `≥200`) · `31` relative `u32` TOCs · `96` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08df42`, `0x1ccfce`, `0x27f1c0`, `0x378588`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
