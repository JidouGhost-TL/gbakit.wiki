# High Heat Major League Baseball 2003

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHHE-r0-bfaaefa6369572b3.html)**

- **Full Release Title:** High Heat Major League Baseball 2003 (USA)
- **Game Code / Family:** `AHHE` / `AHH`
- **Release Key:** `AHHE-r0-bfaaefa6369572b3`
- **Engine / SDK Community:** `comm-074`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AHHE-r0-bfaaefa6369572b3-boot.png) ![Live VRAM Tiles](screenshots/AHHE-r0-bfaaefa6369572b3-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1230` non-zero tiles · `30` active palettes · VRAM ROM matches: `0/155` · PRAM ROM matches: `0/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`28` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `8` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `299` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001da8`, `0x001eb4`, `0x001fc4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x3bd310`, `0x3d0420`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a9ec8`, `0x1ed2f8`, `0x1f9512`, `0x20556a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
