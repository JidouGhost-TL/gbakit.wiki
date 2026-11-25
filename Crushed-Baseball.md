# Crushed Baseball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCBE-r0-57f111358648bfda.html)**

- **Full Release Title:** Crushed Baseball (USA)
- **Game Code / Family:** `BCBE` / `BCB`
- **Release Key:** `BCBE-r0-57f111358648bfda`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BCBE-r0-57f111358648bfda-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `3` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `15` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `3` `≥200`) · `9` relative `u32` TOCs · `169` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03f72c`, `0x03f7d0`, `0x03f84c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03fbfc`, `0x03fcec`, `0x03fd80`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00c410`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00c4d0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00c40c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00c4d4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00c688`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00c714`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00c408`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00c54c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x054430`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x05443c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0871cc`, `0x094084`, `0x189a0e`, `0x1b4572` · SDK signatures: `MBOOT` at `0x054434`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
