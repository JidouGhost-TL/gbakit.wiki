# Gyakuten Saiban 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3GJ-r0-022664285d8dda22.html)**

- **Full Release Title:** Gyakuten Saiban 2 (Japan)
- **Game Code / Family:** `A3GJ` / `A3G`
- **Release Key:** `A3GJ-r0-022664285d8dda22`
- **Engine / SDK Community:** `comm-049`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A3GJ-r0-022664285d8dda22-boot.png) ![Live VRAM Tiles](screenshots/A3GJ-r0-022664285d8dda22-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1336` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1303` non-zero tiles · `23` active palettes · VRAM ROM matches: `8/112` · PRAM ROM matches: `2/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`13` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `5` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `165` relative `u32` TOCs · `234` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x071160`, `0x0988e4`, `0x0b6a1e`, `0x0bab14`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
