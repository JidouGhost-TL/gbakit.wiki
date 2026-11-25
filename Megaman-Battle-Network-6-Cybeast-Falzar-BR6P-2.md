# Megaman - Battle Network 6 - Cybeast Falzar

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR6P-r0-5c372fc70e7413a2.html)**

- **Full Release Title:** Megaman - Battle Network 6 - Cybeast Falzar (Europe) (Virtual Console)
- **Game Code / Family:** `BR6P` / `BR6`
- **Release Key:** `BR6P-r0-5c372fc70e7413a2`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII · custom 1-byte charmap (base 'A' = 0x26) (`11` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `73` ROM pointer tables (`≥32` entries, `6` `≥200`) · `30` relative `u32` TOCs · `220` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**, **Wireless Adapter (RFU_V1024)**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x144140`, `0x144200`, `0x14439c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x14420c`, `0x14482c`, `0x14491c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c03cc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c1f1c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c88a0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c03d8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c1f28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c88ac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c03e4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c1f34`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c88b8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1599da`, `0x15a426`, `0x176c4a`, `0x501ab8` · SDK signatures: `MBOOT` at `0x1c03dc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
