# Serious Sam Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AENE-r0-e35b4ec9b8df2631.html)**

- **Full Release Title:** Serious Sam Advance (USA) (En,Fr,De)
- **Game Code / Family:** `AENE` / `AEN`
- **Release Key:** `AENE-r0-e35b4ec9b8df2631`
- **Engine / SDK Community:** `comm-044`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AENE-r0-e35b4ec9b8df2631-boot.png) ![Live VRAM Tiles](screenshots/AENE-r0-e35b4ec9b8df2631-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `53` · RLE (`0x30`): `4` · Compressed Pointer Tables: `2` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/7` · PRAM ROM matches: `2/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,019` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `3` `≥200`) · `176` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`, `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x014d8c`, `0x014da8`, `0x014e14` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0151c0`, `0x015218`, `0x015340`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ad782`, `0x0b1382`, `0x3fa0dc`, `0x483906`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
