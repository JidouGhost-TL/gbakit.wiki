# Guilty Gear X - Advance Edition

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGXE-r0-4874e061e34556f9.html)**

- **Full Release Title:** Guilty Gear X - Advance Edition (USA)
- **Game Code / Family:** `AGXE` / `AGX`
- **Release Key:** `AGXE-r0-4874e061e34556f9`
- **Engine / SDK Community:** `comm-073`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGXE-r0-4874e061e34556f9-boot.png) ![Live VRAM Tiles](screenshots/AGXE-r0-4874e061e34556f9-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `311` non-zero tiles · `2` active palettes · VRAM ROM matches: `13/39` · PRAM ROM matches: `0/1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `4` `≥200`) · `22` relative `u32` TOCs · `336` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ade24`, `0x0e097c`, `0x745cb6`, `0x75a4c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
