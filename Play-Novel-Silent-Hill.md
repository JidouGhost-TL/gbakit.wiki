# Play Novel - Silent Hill

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASHJ-r0-3beab851017b0c95.html)**

- **Full Release Title:** Play Novel - Silent Hill (Japan)
- **Game Code / Family:** `ASHJ` / `ASH`
- **Release Key:** `ASHJ-r0-3beab851017b0c95`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ASHJ-r0-3beab851017b0c95-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`3` ASCII strings · `74` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `6` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `1` `≥200`) · `5` relative `u32` TOCs · `380` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x021fac`, `0x0222dc`, `0x022334` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0222e4`, `0x02417c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e680c`, `0x2280be`, `0x22871e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
