# Hamster Club 4 - Shigetchi Daidassou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4KJ-r0-e32b4af1802c89d7.html)**

- **Full Release Title:** Hamster Club 4 - Shigetchi Daidassou (Japan)
- **Game Code / Family:** `A4KJ` / `A4K`
- **Release Key:** `A4KJ-r0-e32b4af1802c89d7`
- **Engine / SDK Community:** `comm-043`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A4KJ-r0-e32b4af1802c89d7-boot.png) ![Live VRAM Tiles](screenshots/A4KJ-r0-e32b4af1802c89d7-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `454` · RLE (`0x30`): `0` · Compressed Pointer Tables: `12` · SDK Save Tags: `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `914` non-zero tiles · `24` active palettes · VRAM ROM matches: `0/115` · PRAM ROM matches: `1/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `31` · LZ77 `0x11/12`: `42` · Huffman `0x13`: `19` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `323` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000888`, `0x01711c`, `0x0171b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017588`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05adae`, `0x0a635e`, `0x0e138a`, `0x19b5ba`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
