# Hunter X Hunter - Minna Tomodachi Daisakusen!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8NJ-r0-ab037389b1357bab.html)**

- **Full Release Title:** Hunter X Hunter - Minna Tomodachi Daisakusen!! (Japan)
- **Game Code / Family:** `A8NJ` / `A8N`
- **Release Key:** `A8NJ-r0-ab037389b1357bab`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A8NJ-r0-ab037389b1357bab-boot.png) ![Live VRAM Tiles](screenshots/A8NJ-r0-ab037389b1357bab-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1342` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/173` · PRAM ROM matches: `1/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`11` ASCII strings · `18` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `8` `≥200`) · `5` relative `u32` TOCs · `120` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004220`, `0x004758`, `0x00481c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00425c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1647c0`, `0x3036ea`, `0x3a1be6`, `0x3a3cfe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
