# Mobile Pro Yakyuu - Kantoku no Saihai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMBJ-r0-184ce017a6e62989.html)**

- **Full Release Title:** Mobile Pro Yakyuu - Kantoku no Saihai (Japan)
- **Game Code / Family:** `AMBJ` / `AMB`
- **Release Key:** `AMBJ-r0-184ce017a6e62989`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AMBJ-r0-184ce017a6e62989-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `236` · RLE (`0x30`): `0` · Compressed Pointer Tables: `4` · SDK Save Tags: `FLASH_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`143` ASCII strings · `125` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `41` ROM pointer tables (`≥32` entries, `7` `≥200`) · `84` relative `u32` TOCs · `369` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1916d8`, `0x191a8c`, `0x191ae4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x191a94`, `0x193bc0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3073e2`, `0x629d24`, `0x637bb6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
