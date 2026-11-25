# 2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUFE-r0-6ae7ce9bb46c2624.html)**

- **Full Release Title:** 2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation (USA)
- **Game Code / Family:** `BUFE` / `BUF`
- **Release Key:** `BUFE-r0-6ae7ce9bb46c2624`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BUFE-r0-6ae7ce9bb46c2624-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`, `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `6` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `7` `≥200`) · `14` relative `u32` TOCs · `133` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU-MBOOT)**
- **Wireless Adapter (RFU-MBOOT):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0715ac`, `0x3bfc98`, `0x3c0010` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000740`, `0x06db04`, `0x071594`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7e86c0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07c038`, `0x0e349a`, `0x12e846`, `0x152080` · SDK signatures: `MBOOT` at `0x7e86c4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
