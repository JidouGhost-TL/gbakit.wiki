# Hello Kitty Collection - Miracle Fashion Maker

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKTJ-r0-6f3d81ae707aa797.html)**

- **Full Release Title:** Hello Kitty Collection - Miracle Fashion Maker (Japan)
- **Game Code / Family:** `AKTJ` / `AKT`
- **Release Key:** `AKTJ-r0-6f3d81ae707aa797`
- **Engine / SDK Community:** `comm-027`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AKTJ-r0-6f3d81ae707aa797-boot.png) ![Live VRAM Tiles](screenshots/AKTJ-r0-6f3d81ae707aa797-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1209` · RLE (`0x30`): `0` · Compressed Pointer Tables: `8` · SDK Save Tags: `EEPROM_V121`
- **Live mGBA VRAM/PRAM Probe (600f):** `1077` non-zero tiles · `31` active palettes · VRAM ROM matches: `0/36` · PRAM ROM matches: `4/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `2` `≥200`) · `8` relative `u32` TOCs · `292` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x67769c` · `0x6ee21c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4fe390`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4fe3d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c4924`, `0x119140`, `0x30b628`, `0x339b74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
