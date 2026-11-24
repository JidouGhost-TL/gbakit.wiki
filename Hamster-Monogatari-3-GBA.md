# Hamster Monogatari 3 GBA

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A83J-r0-dd0d85575923f27d.html)**

- **Full Release Title:** Hamster Monogatari 3 GBA (Japan)
- **Game Code / Family:** `A83J` / `A83`
- **Release Key:** `A83J-r0-dd0d85575923f27d`
- **Engine / SDK Community:** `comm-012`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A83J-r0-dd0d85575923f27d-boot.png) ![Live VRAM Tiles](screenshots/A83J-r0-dd0d85575923f27d-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `987` non-zero tiles · `15` active palettes · VRAM ROM matches: `101/121` · PRAM ROM matches: `0/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`10` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `3` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `215` relative `u32` TOCs · `350` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01a570`, `0x01a68c`, `0x01aa58` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a688`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
