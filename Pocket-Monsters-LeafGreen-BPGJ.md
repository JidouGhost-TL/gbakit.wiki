# Pocket Monsters - LeafGreen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPGJ-r1-4b5160d47d671692.html)**

- **Full Release Title:** Pocket Monsters - LeafGreen (Japan) (Rev 1)
- **Game Code / Family:** `BPGJ` / `BPG`
- **Release Key:** `BPGJ-r1-4b5160d47d671692`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 1M`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`14` ASCII strings · `41` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `114` ROM pointer tables (`≥32` entries, `19` `≥200`) · `21` relative `u32` TOCs · `109` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1020)**
- **Wireless Adapter (RFU_V1020):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1020` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0094b0`, `0x009da8`, `0x00a9cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00ac34`, `0x00b20c`, `0x00b2d0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x16a44c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1706d4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xc24a04`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x6bc2e8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x6bc2f4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x3fe0fe`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x3fe10d`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x3fe11c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x3fe12b`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x3fe13a`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x3fe149`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x3fe176`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x3fe158`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x3fe167`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x3fe185`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x3fe194`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10e150`, `0x10e198`, `0x18789e`, `0x1c727e` · SDK signatures: `MBOOT` at `0x6bc2ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
