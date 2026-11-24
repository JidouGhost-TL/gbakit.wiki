# Sigma Star Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3GE-r0-0fa1daa6099ce9a1.html)**

- **Full Release Title:** Sigma Star Saga (USA, Europe)
- **Game Code / Family:** `B3GE` / `B3G`
- **Release Key:** `B3GE-r0-0fa1daa6099ce9a1`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B3GE-r0-0fa1daa6099ce9a1-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `212` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,060` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `5` `≥200`) · `30` relative `u32` TOCs · `197` OAM metasprite hits · FourCC archives: `GAX2`, `WAYF`

### Verified ROM Offsets & Notes (WayForward · RPG / Shooter)

- **Verified Text Encoding:** Plain ASCII dialogue strings
- **Sample String Offset:** `0x5af1c`
- **Relative u32 Archive TOC:** `0x25154C` (334 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x522018`, `0x5ce0e6`, `0x5d3ec4`, `0x5e0482`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
