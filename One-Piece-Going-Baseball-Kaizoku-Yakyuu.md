# One Piece - Going Baseball - Kaizoku Yakyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B08J-r0-e29b4945b934d4a7.html)**

- **Full Release Title:** One Piece - Going Baseball - Kaizoku Yakyuu (Japan)
- **Game Code / Family:** `B08J` / `B08`
- **Release Key:** `B08J-r0-e29b4945b934d4a7`
- **Engine / SDK Community:** `comm-085`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B08J-r0-e29b4945b934d4a7-boot.png) ![Live VRAM Tiles](screenshots/B08J-r0-e29b4945b934d4a7-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `515` non-zero tiles · `12` active palettes · VRAM ROM matches: `58/61` · PRAM ROM matches: `0/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`59` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `3` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `218` ROM pointer tables (`≥32` entries, `13` `≥200`) · `3` relative `u32` TOCs · `281` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005fc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00635c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
