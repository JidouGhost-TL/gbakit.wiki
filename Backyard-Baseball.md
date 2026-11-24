# Backyard Baseball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACKE-r0-7c817528d9848c03.html)**

- **Full Release Title:** Backyard Baseball (USA)
- **Game Code / Family:** `ACKE` / `ACK`
- **Release Key:** `ACKE-r0-7c817528d9848c03`
- **Engine / SDK Community:** `comm-053`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ACKE-r0-7c817528d9848c03-boot.png) ![Loaded](screenshots/ACKE-r0-7c817528d9848c03-loaded.png) ![Live VRAM Tiles](screenshots/ACKE-r0-7c817528d9848c03-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `478` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/59` · PRAM ROM matches: `2/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x20) (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `8` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `3` `≥200`) · `16` relative `u32` TOCs · `365` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0371c0`, `0x037284`, `0x037430` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x037484`, `0x037530`, `0x0375e4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07329c`, `0x2413bc`, `0x3df4fc`, `0x3e884c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
