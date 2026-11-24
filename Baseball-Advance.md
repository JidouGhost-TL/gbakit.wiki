# Baseball Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABPE-r0-7a10e01abe25b3c3.html)**

- **Full Release Title:** Baseball Advance (USA)
- **Game Code / Family:** `ABPE` / `ABP`
- **Release Key:** `ABPE-r0-7a10e01abe25b3c3`
- **Engine / SDK Community:** `comm-068`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ABPE-r0-7a10e01abe25b3c3-boot.png) ![Live VRAM Tiles](screenshots/ABPE-r0-7a10e01abe25b3c3-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `1267` non-zero tiles · `24` active palettes · VRAM ROM matches: `148/150` · PRAM ROM matches: `3/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`118` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `8` relative `u32` TOCs · `403` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x046a04`, `0x046a30`, `0x046b30` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x046e40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a3c00`, `0x0b8752`, `0x0badb4`, `0x0c1352`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
