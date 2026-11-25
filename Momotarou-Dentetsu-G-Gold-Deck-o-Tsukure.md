# Momotarou Dentetsu G - Gold Deck o Tsukure!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM2J-r0-f5853a1d314d9f53.html)**

- **Full Release Title:** Momotarou Dentetsu G - Gold Deck o Tsukure! (Japan)
- **Game Code / Family:** `BM2J` / `BM2`
- **Release Key:** `BM2J-r0-f5853a1d314d9f53`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BM2J-r0-f5853a1d314d9f53-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`71` ASCII strings · `16` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `13` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `4` `≥200`) · `9` relative `u32` TOCs · `616` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d0f94`, `0x0d4d08`, `0x0d4e1c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d4ff0`, `0x0e50b0`, `0x0e5174`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x070bf0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x070d2c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x3a4290`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x3a429c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1374b0`, `0x15469e`, `0x17ad1e`, `0x17b0e8` · SDK signatures: `MBOOT` at `0x3a4294`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
