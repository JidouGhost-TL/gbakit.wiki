# Famicom Mini 15 - Dr. Mario

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FDMJ-r0-5b68373e5b7f6ea7.html)**

- **Full Release Title:** Famicom Mini 15 - Dr. Mario (Japan)
- **Game Code / Family:** `FDMJ` / `FDM`
- **Release Key:** `FDMJ-r0-5b68373e5b7f6ea7`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005b48`, `0x005ebc`, `0x006014` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0011f8`, `0x005e60`, `0x00613c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x006680`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x02b7e4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x00668c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0268a4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x02b7f0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x006698`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x02b7fc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000c5e`, `0x04b6f0`, `0x0662d6`, `0x07361a` · SDK signatures: `MBOOT` at `0x006690`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
