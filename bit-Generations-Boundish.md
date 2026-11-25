# bit Generations - Boundish

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BVDJ-r0-f37ee29693a3c4da.html)**

- **Full Release Title:** bit Generations - Boundish (Japan) (En)
- **Game Code / Family:** `BVDJ` / `BVD`
- **Release Key:** `BVDJ-r0-f37ee29693a3c4da`
- **Engine / SDK Community:** `comm-091`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BVDJ-r0-f37ee29693a3c4da-boot.png) ![Live VRAM Tiles](screenshots/BVDJ-r0-f37ee29693a3c4da-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `676` non-zero tiles · `1` active palettes · VRAM ROM matches: `63/65` · PRAM ROM matches: `0/0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `4` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `26` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0320c4`, `0x032f98`, `0x032fc4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0320b8`, `0x03217c`, `0x035c00`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0449f8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x071508`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x07d6f0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x071514`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0a9c54`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0ebb20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · SDK signatures: `MBOOT` at `0x0449fc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
