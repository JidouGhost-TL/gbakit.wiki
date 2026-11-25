# Konjiki no Gashbell!! The Card Battle for GBA

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKEJ-r0-d01b486ec175fd37.html)**

- **Full Release Title:** Konjiki no Gashbell!! The Card Battle for GBA (Japan)
- **Game Code / Family:** `BKEJ` / `BKE`
- **Release Key:** `BKEJ-r0-d01b486ec175fd37`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKEJ-r0-d01b486ec175fd37-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `200` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `3` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `51` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `191` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1028)**
- **Wireless Adapter (RFU_V1028):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1028` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004f8`, `0x007974`, `0x00c550` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x087cf4`, `0x08a934`, `0x08a9f8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x02deb4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xeab334`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xeab340`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c2dae`, `0x326fb2`, `0x436474`, `0x452e7a` · SDK signatures: `MBOOT` at `0xeab338`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
