# Dragon Ball Z - Buu's Fury

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BG3E-r0-940ad5f01db4465b.html)**

- **Full Release Title:** Dragon Ball Z - Buu's Fury (USA)
- **Game Code / Family:** `BG3E` / `BG3`
- **Release Key:** `BG3E-r0-940ad5f01db4465b`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BG3E-r0-940ad5f01db4465b-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `31` · Huffman `0x13`: `10` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `78` ROM pointer tables (`≥32` entries, `5` `≥200`) · `5` relative `u32` TOCs · `139` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU-MBOOT)**
- **Wireless Adapter (RFU-MBOOT):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x040ea4`, `0x38f1f8`, `0x38f570` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03d4cc`, `0x040e8c`, `0x040f84`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7b7734`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b29ba`, `0x0fdd66`, `0x1215a0`, `0x1515a2` · SDK signatures: `MBOOT` at `0x7b7738`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
