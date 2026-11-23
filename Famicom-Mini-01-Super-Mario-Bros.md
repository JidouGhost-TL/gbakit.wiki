# Famicom Mini 01 - Super Mario Bros.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FSMJ-r1-9d44c1e5cb6ad97c.html)**

- **Full Release Title:** Famicom Mini 01 - Super Mario Bros. (Japan) (En) (Rev 1)
- **Game Code / Family:** `FSMJ` / `FSM`
- **Release Key:** `FSMJ-r1-9d44c1e5cb6ad97c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00510c`, `0x005480`, `0x0055dc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bcc`, `0x005424`, `0x005704`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x009c8c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01478c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01c5a4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x009c98`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x01c5b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0007a2` · SDK signatures: `MBOOT` at `0x009c90`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
