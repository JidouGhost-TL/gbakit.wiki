# Mario Tennis Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTMJ-r0-17e5e2c7f5e683fb.html)**

- **Full Release Title:** Mario Tennis Advance (Japan) (Virtual Console)
- **Game Code / Family:** `BTMJ` / `BTM`
- **Release Key:** `BTMJ-r0-17e5e2c7f5e683fb`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`107` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `12` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `5` `≥200`) · `138` relative `u32` TOCs · `186` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1028)**
- **Wireless Adapter (RFU_V1028):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1028` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01654c`, `0x01664c`, `0x016cec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0171cc`, `0x01ce60`, `0x01cf24`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x021724`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x021730`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04d264`, `0x075dd8`, `0x097bac`, `0x09ae76` · SDK signatures: `MBOOT` at `0x021728`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
