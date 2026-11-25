# Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKJJ-r0-baf7eb66f3d35210.html)**

- **Full Release Title:** Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!! (Japan)
- **Game Code / Family:** `BKJJ` / `BKJ`
- **Release Key:** `BKJJ-r0-baf7eb66f3d35210`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKJJ-r0-baf7eb66f3d35210-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`10` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `4` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `1` `≥200`) · `218` relative `u32` TOCs · `197` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0387d0`, `0x0389bc`, `0x0389f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0387c4`, `0x038888`, `0x038ab4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x2fd934`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x2fd940`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x123948`, `0x155204`, `0x27699a`, `0x288c2a` · SDK signatures: `MBOOT` at `0x2fd938`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
