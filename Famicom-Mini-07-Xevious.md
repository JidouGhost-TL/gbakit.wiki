# Famicom Mini 07 - Xevious

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FXVJ-r0-38b3924b1c39a6be.html)**

- **Full Release Title:** Famicom Mini 07 - Xevious (Japan) (En)
- **Game Code / Family:** `FXVJ` / `FXV`
- **Release Key:** `FXVJ-r0-38b3924b1c39a6be`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FXVJ-r0-38b3924b1c39a6be-boot.png) ![Loaded](screenshots/FXVJ-r0-38b3924b1c39a6be-loaded.png)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005228`, `0x00559c`, `0x0056f8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ce8`, `0x005540`, `0x005820`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x009da8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0149e0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01c914`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x009db4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x01c920`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0008be` · SDK signatures: `MBOOT` at `0x009dac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
