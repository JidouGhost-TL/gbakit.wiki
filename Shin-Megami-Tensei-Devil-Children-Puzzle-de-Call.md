# Shin Megami Tensei - Devil Children - Puzzle de Call!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8ZJ-r0-e79f4c206fa6ff69.html)**

- **Full Release Title:** Shin Megami Tensei - Devil Children - Puzzle de Call! (Japan)
- **Game Code / Family:** `A8ZJ` / `A8Z`
- **Release Key:** `A8ZJ-r0-e79f4c206fa6ff69`
- **Engine / SDK Community:** `comm-064`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A8ZJ-r0-e79f4c206fa6ff69-boot.png) ![Live VRAM Tiles](screenshots/A8ZJ-r0-e79f4c206fa6ff69-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `361` · RLE (`0x30`): `0` · Compressed Pointer Tables: `9` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1533` non-zero tiles · `22` active palettes · VRAM ROM matches: `0/196` · PRAM ROM matches: `2/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `1` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x021844`, `0x0218c4`, `0x0218f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021d90`, `0x021ef8`, `0x021f5c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0248b6`, `0x161276`, `0x1c7cd2`, `0x1c8d2c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
