# Megaman Zero 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A62E-r0-43ab6753ac99d00b.html)**

- **Full Release Title:** Megaman Zero 2 (USA) (Virtual Console)
- **Game Code / Family:** `A62E` / `A62`
- **Release Key:** `A62E-r0-43ab6753ac99d00b`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A62E-r0-43ab6753ac99d00b-boot.png) ![Live VRAM Tiles](screenshots/A62E-r0-43ab6753ac99d00b-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1190` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `1837` non-zero tiles · `26` active palettes · VRAM ROM matches: `17/46` · PRAM ROM matches: `1/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`77` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `7` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `79` ROM pointer tables (`≥32` entries, `7` `≥200`) · `9` relative `u32` TOCs · `335` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0016fc`, `0x001808`, `0x0018cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001324`, `0x001c40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x159aba`, `0x1911f2`, `0x1b8db6`, `0x2c2408`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
