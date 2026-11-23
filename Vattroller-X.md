# Vattroller X

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRXJ-r0-f70d8207bee9d0b0.html)**

- **Full Release Title:** Vattroller X (Japan)
- **Game Code / Family:** `BRXJ` / `BRX`
- **Release Key:** `BRXJ-r0-f70d8207bee9d0b0`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02190c`, `0x0227e0`, `0x02280c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021900`, `0x0219c4`, `0x025448`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0e4938`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0f3f88`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0e4944`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0f3f94`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06de8c`, `0x06df04`, `0x06e014`, `0x06e074` · SDK signatures: `MBOOT` at `0x0e493c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
