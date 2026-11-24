# Cubix - Robots for Everyone - Clash 'N Bash

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACXE-r0-fb5a1df23b68730d.html)**

- **Full Release Title:** Cubix - Robots for Everyone - Clash 'N Bash (USA)
- **Game Code / Family:** `ACXE` / `ACX`
- **Release Key:** `ACXE-r0-fb5a1df23b68730d`
- **Engine / SDK Community:** `comm-025`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACXE-r0-fb5a1df23b68730d-boot.png) ![Live VRAM Tiles](screenshots/ACXE-r0-fb5a1df23b68730d-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **Live mGBA VRAM/PRAM Probe (600f):** `1218` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/153` · PRAM ROM matches: `0/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`73` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `6` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `2` `≥200`) · `14` relative `u32` TOCs · `216` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01da44`, `0x01dce8`, `0x01ddc4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01dce0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d3c8c`, `0x0e2e94`, `0x11536c`, `0x11539c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
