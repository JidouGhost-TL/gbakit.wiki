# Lord of the Rings, The - Nakatsukuni Daisanki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3AJ-r0-c89385633526f32a.html)**

- **Full Release Title:** Lord of the Rings, The - Nakatsukuni Daisanki (Japan)
- **Game Code / Family:** `B3AJ` / `B3A`
- **Release Key:** `B3AJ-r0-c89385633526f32a`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B3AJ-r0-c89385633526f32a-boot.png) ![Loaded](screenshots/B3AJ-r0-c89385633526f32a-loaded.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`47` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `6` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `2` `≥200`) · `92` relative `u32` TOCs · `154` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03c7d8`, `0x03c894`, `0x03cb5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03ccc8`, `0x03cdac`, `0x03ce28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xa2b55c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xa2b568`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bc61a`, `0x0dc688`, `0x141652`, `0x16e9f4` · SDK signatures: `MBOOT` at `0xa2b560`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
