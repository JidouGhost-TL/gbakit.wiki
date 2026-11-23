# Famicom Mini 02 - Donkey Kong

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FDKJ-r0-c3b05c5b0f4fe4ad.html)**

- **Full Release Title:** Famicom Mini 02 - Donkey Kong (Japan) (En)
- **Game Code / Family:** `FDKJ` / `FDK`
- **Release Key:** `FDKJ-r0-c3b05c5b0f4fe4ad`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FDKJ-r0-c3b05c5b0f4fe4ad-boot.png) ![Loaded](screenshots/FDKJ-r0-c3b05c5b0f4fe4ad-loaded.png)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005120`, `0x005494`, `0x0055f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000be0`, `0x005438`, `0x005718`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x009ca0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014784`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01c5b0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x009cac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x01c5bc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0007b6` · SDK signatures: `MBOOT` at `0x009ca4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
