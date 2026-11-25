# Hoshi no Kirby - Kagami no Daimeikyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/MAKO-r0-39bad534da751da0.html)**

- **Full Release Title:** Hoshi no Kirby - Kagami no Daimeikyuu (Japan) (Demo) (Kiosk, GameCube)
- **Game Code / Family:** `MAKO` / `MAK`
- **Release Key:** `MAKO-r0-39bad534da751da0`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/MAKO-r0-39bad534da751da0-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `749` · RLE (`0x30`): `39` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V113`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `13` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `28` ROM pointer tables (`≥32` entries, `9` `≥200`) · `0` relative `u32` TOCs · `214` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x117d44`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0015dc`, `0x01ae4c`, `0x027bcc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02821c`, `0x028e58`, `0x1169b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11848e`, `0x12e00e`, `0x220e9c`, `0x24fdbc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
