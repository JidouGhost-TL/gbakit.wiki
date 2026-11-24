# Inuyasha - Naraku no Wana! Mayoi no Mori no Shoutaijou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIYJ-r0-7a9406267b39082d.html)**

- **Full Release Title:** Inuyasha - Naraku no Wana! Mayoi no Mori no Shoutaijou (Japan)
- **Game Code / Family:** `AIYJ` / `AIY`
- **Release Key:** `AIYJ-r0-7a9406267b39082d`
- **Engine / SDK Community:** `comm-039`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AIYJ-r0-7a9406267b39082d-boot.png) ![Live VRAM Tiles](screenshots/AIYJ-r0-7a9406267b39082d-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1366` non-zero tiles · `20` active palettes · VRAM ROM matches: `9/164` · PRAM ROM matches: `0/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `31` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `19` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `2` `≥200`) · `36` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x015bc8`, `0x015c4c`, `0x015c80` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015f60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x055dca`, `0x0589be`, `0x0984d8`, `0x14adae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
