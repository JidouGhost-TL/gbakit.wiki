# Famicom Mini 11 - Mario Bros.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FMBJ-r0-06438689da8fca36.html)**

- **Full Release Title:** Famicom Mini 11 - Mario Bros. (Japan)
- **Game Code / Family:** `FMBJ` / `FMB`
- **Release Key:** `FMBJ-r0-06438689da8fca36`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/FMBJ-r0-06438689da8fca36-boot.png)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00579c`, `0x005b0c`, `0x005c64` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e30`, `0x005ab0`, `0x005d8c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0062dc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014614`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x018a64`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0062e8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x018a70`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000896`, `0x088b50`, `0x095c28`, `0x0a8fc8` · SDK signatures: `MBOOT` at `0x0062e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
