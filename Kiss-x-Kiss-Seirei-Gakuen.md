# Kiss x Kiss - Seirei Gakuen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2KJ-r0-5d0a400d61e61c3d.html)**

- **Full Release Title:** Kiss x Kiss - Seirei Gakuen (Japan)
- **Game Code / Family:** `B2KJ` / `B2K`
- **Release Key:** `B2KJ-r0-5d0a400d61e61c3d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2KJ-r0-5d0a400d61e61c3d-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `30` · LZ77 `0x11/12`: `36` · Huffman `0x13`: `12` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `197` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006c88`, `0x027d90`, `0x028c64` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x027d84`, `0x027e48`, `0x02b8cc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x334f94`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x334fa0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x087764`, `0x113a00`, `0x1352d2`, `0x147568` · SDK signatures: `MBOOT` at `0x334f98`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
